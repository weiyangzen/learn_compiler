# Research: sources/bpf-next/rust/helpers/cpufreq.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/cpufreq.c`
Purpose: Optional Rust helper for registering energy model data from cpufreq.

Important symbols/configuration: `rust_helper_cpufreq_register_em_with_opp` under `CONFIG_CPU_FREQ`.

Dependencies/integration: Wraps `cpufreq_register_em_with_opp`.

Risks: Helper disappears when cpufreq is off; Rust code must gate accordingly.

Study notes: Another example of config-driven FFI surface.
