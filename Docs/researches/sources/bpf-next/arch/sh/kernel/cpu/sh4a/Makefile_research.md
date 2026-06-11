# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/Makefile

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/Makefile`
- Build manifest for SH-4A families. It selects subtype setup files, per-subtype clock and pinmux backends, SHX3 SMP/intc helpers, shared perf/UBC support, and optional GPIO pinmux.
- Study note: unlike SH3/SH4, most SH4A clocking is subtype-specific rather than generic, which explains the large number of `clock-sh*.o` files below.
