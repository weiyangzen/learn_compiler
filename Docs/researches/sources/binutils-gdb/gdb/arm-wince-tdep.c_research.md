# Research: sources/binutils-gdb/gdb/arm-wince-tdep.c

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/arm-wince-tdep.c`
- Purpose: Windows CE on ARM OSABI glue. It specializes generic ARM behavior for WinCE breakpoints, trampoline skipping, `main` prologue skipping, longjmp layout, and single-stepping.
- Important symbols: `arm_wince_le_breakpoint`, `arm_wince_thumb_le_breakpoint`, `ARM_WINCE_JB_ELEMENT_SIZE`, `ARM_WINCE_JB_PC`, `arm_pe_skip_trampoline_code`, `arm_wince_skip_main_prologue`, `arm_wince_init_abi`, `arm_wince_osabi_sniffer`.
- Dependencies: uses generic ARM hooks from `arm-tdep.h`, Windows ABI init from `windows-tdep.h`, symbol lookup/minsym APIs, memory readers, and gdbarch setter functions.
- Integration role: `arm_wince_init_abi` fills `arm_gdbarch_tdep` fields from `arm-tdep.h` and registers callbacks via `set_gdbarch_*`; `INIT_GDB_FILE` connects the sniffer and ABI init to the architecture registry.
- Risks: trampoline recognition is exact instruction-pattern matching (`ldr ip,[pc]` then `ldr pc,[ip]`), so compiler/linker variations will bypass it. `arm_wince_skip_main_prologue` also assumes a specific `bl __gccmain` pattern and symbol name. Breakpoint bytes are explicitly little-endian and unsuitable for other endian variants.
- Study notes: this file is a good example of how small OSABI modules compose generic ARM machinery rather than reimplementing unwinding/stepping.
