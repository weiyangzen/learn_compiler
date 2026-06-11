# Research: sources/binutils-gdb/gdb/amd64-windows-nat.c

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/amd64-windows-nat.c`
- Provides the native Windows AMD64 register-to-`CONTEXT` mapping layer via `amd64_mappings[]`, using `offsetof(CONTEXT, ...)` for general, segment, x87, XMM, and MXCSR fields.
- `amd64_windows_segment_register_p` is the Windows-specific segment-register predicate used by generic x86 native code.
- `INIT_GDB_FILE (amd64_windows_nat)` sets x86 debug register width to 8 bytes, matching AMD64 hardware breakpoint register size.
- Dependencies are tight on `windows-nat.h`, `x86-nat.h`, `amd64-tdep.h`, and the host `<windows.h>` `CONTEXT` ABI.
- Risk/study note: this file computes offsets from the host SDK, while `amd64-windows-tdep.c` hardcodes a parallel offset table for core/unwind use; keeping those representations aligned is a maintenance risk.
