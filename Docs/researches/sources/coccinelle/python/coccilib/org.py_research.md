# Research: sources/coccinelle/python/coccilib/org.py

## Purpose
Formats Coccinelle match locations as org-mode friendly links and TODO entries.

## Important APIs/Data Structures
Key functions are `build_link`, `print_todo`, `print_link`, `print_safe_todo`, `print_safe_link`, `print_main`, `print_sec`, and `print_secs`.

## Control Flow
The helpers derive a default message from location fields when needed, construct a `view:` link with face and column information, optionally sanitize brackets in messages, and print either TODO headings or plain links.

## Dependencies
No imports; relies on location-like objects exposing `file`, `line`, `column`, and `column_end`.

## Integration Points
Used by `output.py` convenience methods and by Python semantic patch code that wants editor-friendly reports.

## Risks
The formatting is hard-coded for a specific consumer workflow and assumes callers pass non-empty location lists where expected. There is no escaping beyond bracket replacement in the “safe” variants.

## Test/Build Signals
Behavior can be validated by calling the functions with mock location objects and checking the emitted strings.
