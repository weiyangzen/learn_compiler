# Research: sources/bpf-next/drivers/cache/hisi_soc_hha.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/cache/hisi_soc_hha.c`
Purpose: ACPI-discovered HiSilicon Hydra Home Agent driver implementing cache-maintenance operations for hotplug-like coherency flows through the generic cache coherency framework.

Important symbols/configuration: `struct hisi_soc_hha` embeds `struct cache_coherency_ops_inst` first, plus a mutex and MMIO base; ops are `hisi_soc_hha_wbinv()` and `hisi_soc_hha_done()`; maintenance operates on 128-byte granularity using `HISI_HHA_CTRL`, start, and length registers.

Dependencies: `linux/cache_coherency.h` framework, ACPI match `HISI0511`, platform resources/MMIO, and `readl_poll_timeout_atomic()` for completion detection.

Integration role: probe allocates and registers a cache coherency ops instance, mapping one HHA device. The framework can then dispatch writeback+invalidate requests to each registered instance and later call `.done()` to wait for completion.

Risks: the driver intentionally does no address-to-HHA filtering and relies on hardware to ignore irrelevant ranges; only `wbinv` is implemented; overlapping accesses are serialized per instance but not globally across multiple HHAs; zero-size requests are rejected. Completion timeout returns `-EBUSY` before submission or `-ETIMEDOUT` in `.done()`.

Study notes: the locking pattern is simple but important: submission and completion each take the same mutex, so callers must expect serialized asynchronous command usage. Range programming writes `size - 1` because hardware interprets the end as inclusive.
