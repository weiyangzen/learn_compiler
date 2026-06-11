# Research: sources/bpf-next/drivers/nfc/fdp/fdp.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/fdp/fdp.c`
- Purpose: Intel Fields Peak NCI core driver. It wraps an NCI device, performs firmware version discovery, optional OTP/RAM patch download, proprietary vendor commands, clock/VSC programming, and NCI op response/notification handling.
- Important symbols/config: `struct fdp_nci_info`; firmware constants `FDP_OTP_PATCH_NAME`, `FDP_RAM_PATCH_NAME`; setup flow `fdp_nci_setup()` and `fdp_nci_post_setup()`; patch helpers `fdp_nci_patch_otp()/ram()`, `fdp_nci_send_patch()`; NCI op tables `fdp_core_ops[]`, `fdp_prop_ops[]`; exported `fdp_nci_probe()/remove()`.
- Integration/risk/study notes: the driver depends on NCI core services plus a transport-specific `nfc_phy_ops`. Firmware update is synchronous and waitqueue-driven; several waits ignore signal return values and assume patch/reset notifications arrive. Visible parsing risk: `NCI_PARAM_ID_OTP_LIMITED_VERSION` stores into `info->otp_version` rather than `limited_otp_version`, which looks like a likely field mix-up.
