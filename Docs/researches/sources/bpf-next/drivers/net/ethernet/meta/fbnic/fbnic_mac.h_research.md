# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mac.h

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mac.h`
- Purpose: public MAC interface and constants shared across MAC, phylink, and PCI/service code.
- Important symbols/config: pause-storm conversion macros (`FBNIC_MAC_RXB_PS_TO`, default/max timeouts), jumbo limit `FBNIC_MAX_JUMBO_FRAME_SIZE`, PMD/link/FEC/AUI enums, `enum fbnic_sensor_id`, and `struct fbnic_mac` hook table.
- Dependencies/integration: forward-declares `struct fbnic_dev`; prototypes are consumed by phylink, PCI service task, and MAC init paths.
- Risks/study notes: several enums are bitmask-like rather than plain ordinals (`FEC`, `AUI`), so callers rely on bit semantics such as `FBNIC_AUI_MODE_R2` and `FBNIC_AUI_MODE_PAM4`.
