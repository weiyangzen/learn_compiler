# Research: sources/bpf-next/drivers/usb/phy/phy-ulpi.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-ulpi.c`
- Purpose: generic ULPI transceiver helper that identifies a ULPI chip, checks scratch-register integrity, programs OTG/interface/function-control flags, and provides OTG host/VBUS hooks.
- Important symbols/config: `struct ulpi_info`, hardcoded `ulpi_ids[]`, `ulpi_set_otg_flags()`, `ulpi_set_fc_flags()`, `ulpi_set_ic_flags()`, `ulpi_init()`, `ulpi_set_host()`, `ulpi_set_vbus()`, and `devm_otg_ulpi_create()`.
- Dependencies/integration: sits above a `usb_phy_io_ops` transport such as viewport access; populates `struct usb_phy` and `struct usb_otg` for legacy OTG users.
- Risks/study notes: `ulpi_set_host()` and `ulpi_set_vbus()` read ULPI registers without checking negative return values before bit-twiddling; supported IDs are informational only, so unknown chips still proceed if integrity/flag programming succeeds.
