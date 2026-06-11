# Research: sources/bpf-next/arch/arm/mm/cache-l2x0.c

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-l2x0.c`
Core driver for ARM L2C-210/L220/L310 and compatible derivatives (Aurora, BCM variants, Tauros3), providing enable/disable, save/restore, DT parsing, errata workarounds, and `outer_cache` method installation. Important symbols are `struct l2c_init_data`, `l2x0_saved_regs`, `__l2c_init()`, controller-specific backends (`l2c210_*`, `l2c220_*`, `l2c310_*`), DT parsers (`l2x0_of_parse`, `l2c310_of_parse`, `aurora_of_parse`), and PL310 errata hooks for 588369/727915/752271/753970/769419. Its integration role is central: other ARM MM code calls generic `outer_cache` hooks, and this file binds them to the actual hardware controller discovered by platform or DT. Risks/study notes: this is a high-complexity hardware abstraction layer with many silicon-specific branches; secure-vs-nonsecure register access, auxiliary-control masking, and errata-specific method replacement are all correctness-critical.
