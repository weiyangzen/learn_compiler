# Research: sources/bpf-next/drivers/nfc/pn544/mei.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/pn544/mei.c`
- Purpose: minimal MEI transport binding for the PN544 HCI core.
- Important symbols: `pn544_mei_probe()`, `pn544_mei_remove()`, `pn544_mei_tbl`, and `module_mei_cl_driver`.
- Dependencies: Intel MEI NFC PHY helper (`../mei_phy.h`) and the shared PN544 HCI core.
- Integration role: allocates an `nfc_mei_phy`, probes the PN544 core with `LLC_NOP_NAME` and MEI framing sizes, and tears everything down on remove.
- Risks: no firmware-download callback is provided here, so MEI-backed devices cannot use the I2C firmware path. Error handling is simple and fully dependent on `nfc_mei_phy_alloc()` / `pn544_hci_probe()`.
- Study notes: this file is essentially adapter glue; nearly all behavior lives in `pn544.c` and the MEI PHY helper outside this subset.
