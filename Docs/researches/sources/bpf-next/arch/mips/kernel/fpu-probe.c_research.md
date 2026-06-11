# Research: sources/bpf-next/arch/mips/kernel/fpu-probe.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/fpu-probe.c`
Purpose: boot-time FPU capability probing and policy selection for MIPS hardware FPU vs emulator paths.

Key symbols/configuration: `cpu_get_fpu_id()`, `__cpu_has_fpu()`, `cpu_set_fpu_opts()`, `cpu_set_nofpu_opts()`, `cpu_set_fpu_fcsr_mask()`, `cpu_set_fpu_2008()`, `cpu_set_nofpu_2008()`, `cpu_set_nan_2008()`. The static `ieee754` mode is set by `early_param("ieee754", ...)`; `__setup("nofpu", ...)` forces emulator mode. State is written into `struct cpuinfo_mips` fields such as `fpu_id`, `fpu_csr31`, `fpu_msk31`, and `options`.

Dependencies/integration: heavily depends on CP0/CP1 register helpers, MIPS ISA level flags, and global boot CPU state (`boot_cpu_data`, `mips_use_nan_*`). This file is the bridge between raw hardware probing and higher-level ELF/FPU emulation ABI behavior.

Risks/study notes: probing temporarily enables the FPU and rewrites FCSR bits, so correctness depends on restoring status/register state precisely. NaN/ABS2008 handling is ABI-sensitive: user binary acceptance and emulator behavior change based on boot params and probed capabilities. `mips_nofpu_msk31` preserves boot CPU-derived emulator mask for later `nofpu` transitions.
