# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/mac.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/mac.c`
Purpose: generic FMan MAC platform driver that discovers FMan MAC nodes, binds associated FMan core and port devices, selects the correct MAC backend (`dtsec`, `tgec`, `memac`), and instantiates a child `"dpaa-ethernet"` platform device. Important symbols: `mac_probe()`, `mac_remove()`, `mac_match[]`, `dpaa_eth_add_device()`, and `mac_exception()` callback wiring. Dependencies/integration: bridges DT, FMan core (`fman_bind()`), FMan ports (`fman_port_bind()`), phylink-facing `mac_device`, and backend-specific init routines from `fman_dtsec.h`, `fman_tgec.h`, `fman_memac.h`. Risks/study notes: reference-count handling is subtle because `of_find_device_by_node()` and bind helpers both take refs; probe hard-requires exactly `PORT_NUM == 2` port phandles.
