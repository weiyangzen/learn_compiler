# Research: sources/bpf-next/arch/mips/kernel/Makefile

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/Makefile`
- Purpose: top-level build manifest for generic MIPS kernel objects.
- Important symbols/config: core always-built objects, config-gated clockevent/clocksource/IRQ/SMP/FPU/kexec/perf/etc objects, special `sw-y` switch code selection, `vmlinux.lds` generation, custom `CFLAGS_cpu-bugs64.o`.
- Dependencies/integration: this file expresses architecture feature composition and is the map from Kconfig symbols to implementation units.
- Risks/study notes: many subsystems are mutually exclusive or ABI-specific (`scall32-o32.o`, compat signal files, R3K probe split); build behavior is dominated by config combinatorics here.
