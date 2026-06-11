# Research: sources/bpf-next/arch/riscv/kernel/traps_misaligned.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/traps_misaligned.c`
Software emulation and capability detection for misaligned loads/stores, including optional vector probing. It decodes the faulting instruction, reads/writes the misaligned data bytewise, and synthesizes the architecturally correct destination register result where supported.

Important helpers are `get_insn()`, `handle_scalar_misaligned_load()`, `handle_scalar_misaligned_store()`, `handle_vector_misaligned_load()`, and CPU capability probes like `check_unaligned_access_emulated_all_cpus()` and `cpu_online_unaligned_access_init()`. It tracks runtime properties in per-CPU variables `misaligned_access_speed` and `vector_misaligned_access`, and can request firmware delegation via `SBI_FWFT_MISALIGNED_EXC_DELEG`.

Integration role spans trap handling, hwprobe reporting, PR_UNALIGN support, and CPU hotplug. Risks are decoder completeness and register semantics, especially for compressed and FP instructions; unsupported forms must cleanly fall back to faulting behavior.
