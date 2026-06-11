# Research: sources/bpf-next/arch/sparc/kernel/smp_32.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/smp_32.c`
- Purpose: generic 32-bit SPARC SMP bring-up/control layer shared across sun4m, sun4d, and LEON backends.
- Important symbols: `sparc32_ipi_ops`, `smp_prepare_cpus()`, `__cpu_up()`, `smp_callin()`, `sparc_start_secondary()`, `arch_send_call_function_*()`, `arch_smp_send_reschedule()`, `smp_setup_cpu_possible_map()`.
- Dependencies: backend hooks (`smp4m_*`, `smp4d_*`, `leon_*`), PROM CPU discovery (`cpu_find_by_instance`, `cpu_find_by_mid`), per-CPU `cpu_data`, and generic Linux SMP/IRQ helpers.
- Integration/risk/study: dispatch is heavily `sparc_cpu_model`-switched with `BUG()` on unsupported models; secondary boot ordering depends on `smp_commenced_mask`, `cpu_online()`, and architecture-specific pre-start/pre-online hooks.
