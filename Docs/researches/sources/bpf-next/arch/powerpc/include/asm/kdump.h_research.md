# Research: sources/bpf-next/arch/powerpc/include/asm/kdump.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kdump.h`
Crash-dump/kdump address constants and trampoline declarations for PPC. Important configuration is `CONFIG_CRASH_DUMP`, `CONFIG_NONSTATIC_KERNEL`, and `__powerpc64__`, which decide whether trampoline addresses are physical or `PAGE_OFFSET`-biased virtual addresses and whether `reserve_kdump_trampoline()` / `setup_kdump_trampoline()` are real or stubs. `KDUMP_KERNELBASE`, `KDUMP_RESERVE_LIMIT`, `KDUMP_TRAMPOLINE_START/END`, and `KDUMP_MIN_TCE_ENTRIES` are the central definitions. Risk/study note: the address-mode split between PPC64 and PPC32 is easy to misuse during early-boot or relocation work.
