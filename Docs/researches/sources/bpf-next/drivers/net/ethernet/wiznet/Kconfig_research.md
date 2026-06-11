# Research: sources/bpf-next/drivers/net/ethernet/wiznet/Kconfig

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/wiznet/Kconfig`
Purpose: Kconfig menu for WIZnet Ethernet drivers and bus-mode selection.

Important symbols/configuration:
- Vendor gate `NET_VENDOR_WIZNET`.
- Driver symbols: `WIZNET_W5100`, `WIZNET_W5300`, `WIZNET_W5100_SPI`.
- Choice block controls `WIZNET_BUS_DIRECT`, `WIZNET_BUS_INDIRECT`, or runtime-selected `WIZNET_BUS_ANY`.

Dependencies:
- `HAS_IOMEM` for MMIO parts, `SPI` for the SPI transport driver.

Integration role:
- Compile-time selection influences low-level access model in `w5100.c`/`w5300.c`; `CONFIG_WIZNET_BUS_*` directly changes code paths.

Risks:
- The bus-mode choice affects generated code, not just runtime defaults. Driver behavior and required MMIO resource size differ materially between choices.

Study notes:
- `WIZNET_W5100_SPI` depends on both `WIZNET_BUS_ANY` and `WIZNET_W5100`, reflecting that SPI is treated as a runtime-selected transport variant under the W5100 family umbrella.
