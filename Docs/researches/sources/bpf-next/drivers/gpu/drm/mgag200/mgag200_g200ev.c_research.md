# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200ev.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200ev.c`
Purpose: G200EV-specific register defaults, PLL programming, HIPRI tuning, and custom CRTC enable ordering. Important symbols: `mgag200_g200ev_init_registers()`, `mgag200_g200ev_set_hiprilvl()`, `mgag200_g200ev_pixpllc_atomic_check()/update()`, custom `mgag200_g200ev_crtc_helper_atomic_enable()`, and device create. Dependencies/integration: shared pipeline shape plus BMC VGA output. Risks/study notes: HIPRI is reduced to a fixed `0x00`; PLL update toggles extra status bits and clocks with several delays; the custom enable path mirrors ER/SE behavior rather than the generic helper.
