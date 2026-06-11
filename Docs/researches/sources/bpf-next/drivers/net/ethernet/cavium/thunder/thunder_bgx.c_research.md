# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_bgx.c

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_bgx.c`
Physical BGX/RGX MAC/LMAC driver. It discovers MAC blocks, reads firmware-provided lane/mode configuration, initializes SGMII/XAUI/XFI/RGMII paths, manages multicast/DMAC filtering, polls or tracks link state, and exports services to NIC PF/VF code.

Important symbols/configuration: exported topology/state helpers `bgx_get_map()`, `bgx_get_lmac_count()`, `bgx_get_lmac_link_state()`, `bgx_get/set_lmac_mac()`; filter management via `bgx_set_dmac_cam_filter()`, `bgx_set_xcast_mode()`, `bgx_reset_xcast_mode()`; per-LMAC enable paths `bgx_lmac_sgmii_init()`, `bgx_lmac_xaui_init()`, `bgx_lmac_enable()`; ACPI/OF PHY discovery helpers.

Dependencies/integration: depends on `thunder_bgx.h` register map and public API, on Linux PHY/OF/ACPI layers, and on `thunder_xcv.c` for RGX/XCV RGMII bring-up. Other Thunder NIC components use its exported symbols for link state, MAC filters, stats, loopback, PTP RX timestamp insertion, and pause settings.

Risks: the driver trusts low-level firmware to preconfigure QLM/LMAC mode and sometimes autoneg state; global `bgx_vnic[]` is shared exported state; multicast filter accounting is per-VF via `vf_map` and must stay consistent across resets; link maintenance mixes PHY callbacks and polling workqueues depending on mode.

Study notes: separate the code mentally into four concerns: topology discovery (`bgx_get_qlm_mode()`), PHY enumeration (`bgx_init_*_phy()`), MAC init (`bgx_lmac_*_init()`), and exported service helpers used by the NIC side.
