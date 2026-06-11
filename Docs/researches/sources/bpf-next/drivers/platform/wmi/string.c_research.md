# Research: sources/bpf-next/drivers/platform/wmi/string.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/string.c`
- Purpose: UTF-16LE/UTF-8 conversion helpers for `struct wmi_string`.
- Important symbols: `wmi_string_to_utf8s()` uses `utf16s_to_utf8s`, NUL-terminates output, and returns produced byte count; `wmi_string_from_utf8s()` does the inverse and sets the WMI length field including trailing UTF-16 NUL.
- Integration role: generic utility layer exported to WMI consumers, separate from ACPI-object marshalling.
- Dependencies: NLS conversion helpers, `struct wmi_string`, endian helpers.
- Risks: conversion truncates when buffers are sized to leave room for a NUL terminator; invalid UTF-8/UTF-16 is delegated to helper behavior, so callers need to interpret partial conversion carefully.
- Study notes: note the semantic difference from `wmi_marshal_string()` in `marshalling.c`: this file supports full UTF-8/UTF-16 conversion, while ACPI method strings are restricted to ASCII.
