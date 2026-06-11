# Research: sources/bpf-next/drivers/bluetooth/ath3k.c

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/bluetooth/ath3k.c`
- Purpose: USB firmware loader for Atheros AR30xx controllers, especially AR3011/AR3012 devices needing patch/sysconfig download before normal operation.
- Important symbols/configuration: `ath3k_table` and `ath3k_blist_tbl` enumerate supported VID/PIDs and identify AR3012-class devices via `BTUSB_ATH3012`; `ath3k_load_firmware`, `ath3k_load_fwfile`, `ath3k_load_patch`, `ath3k_load_syscfg`, and `ath3k_set_normal_mode` implement the firmware state machine; USB vendor requests include `ATH3K_DNLOAD`, `ATH3K_GETSTATE`, `ATH3K_GETVERSION`, and `ATH3K_SET_NORMAL_MODE`.
- Dependencies: USB control/bulk transfer APIs, firmware loader, Bluetooth logging helpers, little-endian helpers, and device-specific DFU-like firmware formats in `ar3k/...`.
- Integration role: it is not the HCI transport itself; it prepares hardware so the generic USB Bluetooth transport stack can later bind to the post-download device identity/state.
- Risks: firmware filename derivation depends on ROM/build version and reference clock; `ath3k_switch_pid()` changes USB identity after firmware load; AR3012 probe short-circuits on newer `bcdDevice` values; failures during patch/syscfg sequencing leave the device mid-initialization.
- Study notes: probe path splits cleanly into “legacy single firmware blob” vs “AR3012 patch + syscfg + normal mode + PID switch”; that bifurcation is the main behavior to remember.
