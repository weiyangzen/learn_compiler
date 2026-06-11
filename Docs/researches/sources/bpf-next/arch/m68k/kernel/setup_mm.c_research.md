# Research: sources/bpf-next/arch/m68k/kernel/setup_mm.c

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/setup_mm.c`
- MMU system setup: parses bootinfo, records machine/CPU/FPU/MMU state, runs machine `config_*`, reserves initrd, initializes paging, ISA/NVRAM/NATFEAT/DVMA extras, and provides `/proc/cpuinfo` plus optional `/proc/hardware`.
- Important symbols: globals `m68k_machtype`, `m68k_cputype`, `m68k_mmutype`, `m68k_memory[]`, `mach_*` function pointers; `m68k_parse_bootinfo()`, `setup_arch()`, `arch_cpu_finalize_init()`, `arch_nvram_ops`.
- Integration/risk/study notes: depends directly on `head.S`-initialized CPU fields and bootinfo layout. Unknown tags are delegated by machine type. Security-relevant detail: `BI_RNG_SEED` is consumed and zeroed to prevent reuse across kexec.
