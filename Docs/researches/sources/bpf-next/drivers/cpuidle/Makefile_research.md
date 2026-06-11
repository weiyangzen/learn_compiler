# Research: sources/bpf-next/drivers/cpuidle/Makefile

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/Makefile`
Purpose: build manifest for the cpuidle core, generic helpers, and architecture/SoC-specific drivers. Important configuration links: core objects `cpuidle.o driver.o governor.o sysfs.o governors/`, optional `coupled.o`, DT helpers, haltpoll, and per-arch SoC drivers keyed off Kconfig symbols. Integration/risk: it encodes which optional helpers must be present for downstream drivers, e.g. `coupled.o` only when `CONFIG_ARCH_NEEDS_CPU_IDLE_COUPLED`; mistakes here would be unresolved symbol or feature-drop issues rather than runtime bugs. Study note: useful for tracing which objects are framework-wide versus platform-local.
