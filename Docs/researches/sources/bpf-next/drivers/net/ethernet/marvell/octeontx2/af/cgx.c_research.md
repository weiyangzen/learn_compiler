# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx.c

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx.c`
- Purpose: large PCI driver and service layer for CGX/RPM MAC blocks: probe/remove, LMAC discovery, firmware-command transport, link events, MAC address filter management, pause/PFC/PTP controls, stats, and link mode/FEC operations.
- Important symbols/flow: global `cgx_list`; device detection via `cgx_id_table` and `is_dev_rpm`; register helpers `cgx_read/write`; firmware path `cgx_fwi_cmd_send`/`cgx_fwi_cmd_generic`/interrupt handler; LMAC management via `cgx_lmac_*`; ops table `cgx_mac_ops`; probe path sets `mac_ops`, maps BAR, allocates MSI-X, initializes workqueue, features, and LMACs.
- Dependencies/integration/risk: deeply coupled to `cgx.h`, `cgx_fw_if.h`, `rvu.h`, `rpm.h`, bitmap/xarray/irq/workqueue/kernel net helpers, and platform-specific `mac_ops`. Risks: high hardware/firmware coupling, concurrency around command completion and link events, many silent register-side state transitions, and some functions assume valid `cgx`/`lmac` after minimal checks.
