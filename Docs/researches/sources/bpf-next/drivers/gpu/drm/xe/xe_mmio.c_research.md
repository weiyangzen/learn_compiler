# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mmio.c

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio.c`
- Purpose: owns BAR mapping and raw register access helpers for Xe MMIO, including multi-tile BAR partitioning, SR-IOV VF indirection, 64-bit read helpers, and polling waits.
- Important symbols/configuration: `xe_mmio_probe_early()` maps the full `GTTMMADR_BAR`; `xe_mmio_probe_tiles()` partitions remote tiles at `SZ_16M`; read/write helpers (`xe_mmio_read32`, `xe_mmio_write32`, etc.) all route through `xe_mmio_adjusted_addr()`; `xe_mmio_read64_2x32()` stabilizes upper/lower dword reads; `xe_mmio_wait32[_not]()` implements exponential-backoff polling.
- Dependencies/integration/risks: depends on PCI BAR layout, MMIO tracing, workarounds (`mmio_flush_pending_writes()`), MCR/SR-IOV helpers, and per-tile setup; address adjustment, VF-vs-PF access routing, and timeout semantics are central study points.
