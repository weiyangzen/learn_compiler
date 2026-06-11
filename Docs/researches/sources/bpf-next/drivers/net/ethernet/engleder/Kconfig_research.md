# Research: sources/bpf-next/drivers/net/ethernet/engleder/Kconfig

Source group: `group-002447-753649c4d895`
Grouped report: `Docs/researches/groups/group-002447-753649c4d895_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/Kconfig`
- Purpose: Kconfig entry point for Engleder Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_ENGLEDER` vendor menu, `TSNEP` driver option, and `TSNEP_SELFTESTS` optional self-test support. `TSNEP` depends on MMIO, DMA, and optional PTP clock support, and selects `PHYLIB` and `PAGE_POOL`.
- Dependencies: hooks into the kernel networking Kconfig tree; build/runtime capabilities are constrained by `HAS_IOMEM`, `HAS_DMA`, and `PTP_1588_CLOCK_OPTIONAL`.
- Integration role: controls whether the TSN endpoint driver and its optional test code are compiled, and ensures required subsystems are enabled.
- Risks: `TSNEP_SELFTESTS` is compile-time gated, so callers must provide stubs when disabled; the driver also implicitly depends on page-pool and PHY infrastructure via `select`.
- Study notes: read together with the local `Makefile` and the `#if IS_ENABLED(CONFIG_TSNEP_SELFTESTS)` block in `tsnep.h`.
