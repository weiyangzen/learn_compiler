# Research: sources/bpf-next/drivers/cache/sifive_ccache.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/cache/sifive_ccache.c`
Purpose: SiFive composable cache controller driver providing ECC interrupt handling, cache topology exposure, optional nonstandard RISC-V cache ops, and a debugfs ECC injection hook.

Important symbols/configuration: global `ccache_base`, `g_irq[]`, and `level`; DT match table includes SiFive, StarFive, and Eswin compatibles with quirk bits `QUIRK_NONSTANDARD_CACHE_OPS` and `QUIRK_BROKEN_DATA_UNCORR`; `ccache_mgmt_ops` maps all DMA cache ops to controller flush-by-physical-address; sysfs-private attribute `number_of_ways_enabled` is attached to the cacheinfo leaf at the configured `cache-level`.

Dependencies: RISC-V cacheinfo/noncoherent cache-op infrastructure, platform IRQs, OF address lookup, debugfs, and `soc/sifive/sifive_ccache.h` for notifier event types.

Integration role: `sifive_ccache_init()` runs at `arch_initcall()`, finds the controller node, ioremaps it, reads topology, optionally installs nonstandard cache ops and cacheinfo hooks, sets up debugfs, then registers a platform driver. The platform probe only wires ECC interrupts and reports/cascades errors through an atomic notifier chain.

Risks: strong reliance on global singleton state; init and probe are split, so MMIO is established before platform-driver binding; uncorrectable directory ECC triggers `panic()`, while data uncorrectable may be skipped for broken hardware; flush ops assume 64-byte lines and simply push aligned physical lines through FLUSH32/64 registers. The init path does not unregister anything on later failures beyond `iounmap()`.

Study notes: separate the two roles mentally: early architecture integration in `sifive_ccache_init()` and runtime IRQ/ECC service in `sifive_ccache_probe()/ccache_int_handler()`. The notifier chain is the extensibility point for external error consumers.
