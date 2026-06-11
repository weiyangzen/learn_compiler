# Research: sources/binutils-gdb/include/gdb/gdb-index.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/gdb/gdb-index.h`
Purpose: published bit layout for `.gdb_index` CU-reference words so non-GDB tools can read/write them. Important symbols: macros for static/global bit, symbol-kind enum and extraction/setters, reserved-field extraction, and 24-bit CU index mask/setters. Integration role: shared contract for GDB, `readelf`, and any producer of `.gdb_index`. Risk: setters OR into the word and do not clear prior contents, so callers must start from zeroed storage or mask manually.
