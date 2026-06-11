# Research: sources/bpf-next/arch/arm64/include/asm/kgdb.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kgdb.h`
- Purpose: describes arm64 KGDB breakpoint hooks and the GDB remote register packet layout expected by most AArch64 GDB versions.
- Key symbols/config: `arch_kgdb_breakpoint()` emits `brk` with `KGDB_COMPILED_DBG_BRK_IMM`; register sizing macros `_GP_REGS`, `_FP_REGS`, `DBG_MAX_REG_NUM`, `BUFMAX`, `NUMREGBYTES` encode the remote protocol’s 32-bit `PSTATE` convention.
- Integration/risk/study: depends on `ptrace.h` and `debug-monitors.h`; the long comment matters because kernel-internal state is 64-bit but KGDB intentionally matches the historical remote protocol, so custom GDB register descriptions may be needed for incompatible clients.
