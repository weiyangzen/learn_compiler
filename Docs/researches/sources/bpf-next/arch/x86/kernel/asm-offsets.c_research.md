# Research: sources/bpf-next/arch/x86/kernel/asm-offsets.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/asm-offsets.c`
- Purpose: build-time generator for numeric structure offsets and sizes consumed by x86 assembly sources.
- Important symbols/configuration: `COMPILE_OFFSETS`, `common()`, `OFFSET()`, `DEFINE()`, `BLANK()`, inclusion of either `asm-offsets_32.c` or `asm-offsets_64.c` based on `CONFIG_X86_32`.
- Dependencies: x86 core structs (`cpuinfo_x86`, `task_struct`, `pt_regs`, `boot_params`, `tss_struct`, `tlb_state`, `cpu_entry_area`, `tdx_module_args`), optional Xen and ARIA crypto structs via config guards.
- Integration role: emits ABI-critical constants for hand-written entry/exception/boot/crypto assembly; assembly correctness depends on these offsets matching C layout exactly.
- Risks: any struct layout change without regenerating consumers breaks assembly silently at runtime; config-conditional emission means assembly must be aligned with Kconfig combinations.
- Study notes: this file is not runtime logic; treat it as the canonical map from C layout to asm constants, with 32-bit and 64-bit specifics delegated to the companion files.
