# Research: sources/bpf-next/drivers/net/ethernet/i825xx/Kconfig

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/i825xx/Kconfig`
- **Purpose:** Build-time selection for Intel 82586/82593/82596 family drivers.
- **Important symbols/config:** `NET_VENDOR_I825XX` umbrella plus per-platform configs `ARM_ETHER1`, `BVME6000_NET`, `LASI_82596`, `MVME16x_NET`, `SNI_82596`, `SUN3_82586`.
- **Dependencies/integration:** Drives which source files in the local `Makefile` get built.
- **Risks/study notes:** Targets are architecture-specific and mostly legacy; several are `tristate`, but the umbrella entry is only a menu gate.
