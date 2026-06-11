# Research: sources/binutils-gdb/gdb/i386-windows-nat.c

Source group: `group-000319-ddac29364462`
Grouped report: `Docs/researches/groups/group-000319-ddac29364462_research.md`

## `sources/binutils-gdb/gdb/i386-windows-nat.c`
- Purpose: native Windows-side i386 register layout glue, mapping GDB’s i386 register order onto offsets inside the Windows thread `CONTEXT` structure.
- Important symbols/configuration: `i386_mappings[]`, `i386_windows_segment_register_p`, `INIT_GDB_FILE (i386_windows_nat)`.
- `i386_mappings[]` is a flat offset table covering GPRs, segment registers, x87 `FloatSave` fields, XMM0-7, and `MXCSR`. On `__x86_64__` builds it aliases `CONTEXT` to `WOW64_CONTEXT`, so the same table targets 32-bit inferiors under WOW64.
- Dependencies: `windows-nat.h`, `x86-nat.h`, `i386-tdep.h`, and `<windows.h>`.
- Integration role: feeds Windows native register fetch/store code elsewhere via `i386_mappings`; `i386_windows_segment_register_p` exposes x86 segment-register classification; init code sets hardware debug-register width to 4 bytes on non-`__x86_64__`.
- Risks: all offsets are compile-time structure-layout assumptions against Windows headers; the WOW64 alias means host/target bitness handling is delicate; only XMM0-7 are mapped here, so wider vector-state handling must come from other paths.
- Study notes: this file is intentionally small; the main thing to inspect is how `context_offset(...)` keeps the mapping table aligned with the platform SDK’s `CONTEXT` layout.
