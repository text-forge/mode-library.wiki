In Text Forge, modes enable interaction with various types of files. Modes are located in the `modes/` folder, each within its own dedicated folder. Currently, Text Forge uses this structure for every mode.
```
modes/
    mode_name/
        mode.cfg
        mode.gd
        highlighter.tres
```

> [!Important]
> If you want to create a new mode, using project source in Godot and duplicate and edit existing modes is highly recommended! 

## 1- `mode.cfg`

In this file, the mode information is specified. Each mode must have a `mode.cfg` file with the following structure:
```
[mode]

name="INI"
description="Simple INI configuration mode"
author="Text Forge Team"
version="1.0.0"
extensions=["ini", "cfg", "tres", "tscn", "godot"]
```
Modes are selected based on file extensions. If no suitable mode is found, the editor uses a pseudo-mode based on UTF-8. If more than one suitable mode exists, the priority is given to the mode that has been in use so far. If that mode is not compatible, a menu containing compatible modes is displayed to the user, showing the mode name and its description.

## 2- `mode.gd`

This script handle any functionality for mode, this script should extends `Node` and have these functions:
```
func load_file(path: String) -> String
func save_file(path: String) -> void
func auto_format() -> void
```
Modes can transfer data within editor using `Global` autoload, it's a API between all part of project and internal API for editor.

## 3- `highlighter.tres`

This file is a resource similar to Godot's CodeHighlighter, with group editing capabilities. The best way to edit and create it is by duplicating a highlighter from the official modes through Godot in the project source. However, you can also edit it manually (editing is also possible through Text Forge itself in INI mode). This is a sample file (if you duplicated the file through Godot, do not change the created UIDs, just change colors and arrays):
```
; Following UID is not particularly important because Text Forge uses the file path to load the highlighter.
[gd_resource type="Resource" script_class="Highlighter" load_steps=2 format=3 uid="->uid<-"]

; Following UID is better to have been created with Godot, it does not disrupt performance but causes a warning to be displayed.
[ext_resource type="Script" uid="uid://->uid<-" path="res://resources/highlighter.gd" id="1_ewqo8"]

[resource]
script = ExtResource("->RID<-") ; <- Must be created through Godot and be unique
number_color = Color(0.85, 1, 0.7, 1)
symbol_color = Color(0.7, 0.8, 1, 1)
function_color = Color(0.35, 0.7, 1, 1)
member_variable_color = Color(0.8, 0.85, 1, 1)
keyword_colors = Dictionary[Color, PackedStringArray]({
    Color(1, 0.45, 0.55, 1): PackedStringArray("def", "class", "lambda", "return", "yield", "try", "except", "finally", "raise"),
    Color(1, 0.6, 0.85, 1): PackedStringArray("if", "elif", "else", "for", "while", "break", "continue", "pass", "with", "as", "assert"),
    Color(1, 0.7, 0.5, 1): PackedStringArray("import", "from", "global", "nonlocal", "del", "and", "or", "not", "in", "is"),
    Color(0.9, 0.8, 0.6, 1): PackedStringArray("True", "False", "None")
})
member_keyword_colors = Dictionary[Color, PackedStringArray]({})
code_regions = Dictionary[Color, PackedStringArray]({
    Color(1, 0.92, 0.64, 1): PackedStringArray("\"", "\"", "n"),
    Color(1, 0.92, 0.64, 1): PackedStringArray("\'", "\'", "n"),
    Color(0.8, 0.81, 0.82, 0.5): PackedStringArray("#", "", "y")
})
metadata/_custom_type_script = "uid://bs1v1upam6vpq" ; This UID is not particularly important, but you can use this value
```