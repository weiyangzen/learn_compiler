# Research: sources/bpf-next/include/soc/imx/cpuidle.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/imx/cpuidle.h`
Tiny config-gated declaration wrapper for two i.MX6Q cpuidle hooks: `imx6q_cpuidle_fec_irqs_used()` and `_unused()`, with no-op stubs when unsupported.

Integration role is optional coordination between FEC IRQ use and cpuidle policy. Risk is minimal; the primary concern is callers assuming functionality when it may compile to no-ops. Study note: this is a classic lightweight feature hook header.
