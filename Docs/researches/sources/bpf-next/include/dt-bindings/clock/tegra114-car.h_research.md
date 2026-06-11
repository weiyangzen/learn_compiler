# Research: sources/bpf-next/include/dt-bindings/clock/tegra114-car.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra114-car.h`
Purpose: Tegra114 CAR binding constants with raw-enable-bit-aligned IDs plus extended derived/special clocks. Important symbols: comments document that IDs `0..159` largely mirror CAR register bits, while shared-bit cases get separate aliases above `192`; later sections expose PLLs, sync clocks, muxes, and derived sources up to `TEGRA114_CLK_CLK_MAX`. Dependencies/integration: DT consumers and CAR driver must honor the special shared-bit semantics. Risks/study: several names intentionally alias identical hardware bits (`UARTB/VFIR`, `SPDIF_IN/OUT`, VI pairs, fuse pairs), so treating IDs as simple register bits is unsafe.
