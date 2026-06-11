# Research: sources/bpf-next/drivers/usb/phy/phy-ulpi-viewport.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-ulpi-viewport.c`
- Purpose: tiny transport layer implementing ULPI register reads/writes through a memory-mapped ULPI viewport register.
- Important symbols/config: `ULPI_VIEW_*` bit definitions, `ulpi_viewport_wait()`, `ulpi_viewport_read()`, `ulpi_viewport_write()`, and exported `ulpi_viewport_access_ops`.
- Dependencies/integration: depends on `usb_phy->io_priv` pointing at the viewport MMIO window and is consumed by ULPI-based PHY drivers such as the Tegra ULPI path.
- Risks/study notes: all transactions depend on short atomic polling timeouts; there is no controller-specific recovery beyond returning the timeout/error.
