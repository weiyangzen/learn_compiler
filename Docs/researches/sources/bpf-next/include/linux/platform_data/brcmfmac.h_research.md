# Research: sources/bpf-next/include/linux/platform_data/brcmfmac.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/brcmfmac.h`
Rich platform-data contract for Broadcom FullMAC Wi-Fi devices. It defines supported bus types, SDIO-specific tuning (`brcmfmac_sdio_pd`), country-code translation tables (`brcmfmac_pd_cc*`), per-device identification/config (`brcmfmac_pd_device`), and top-level power/firmware path/device array data (`brcmfmac_platform_data`). Study notes: this is effectively a board-support ABI for the driver, with flexible-array members and boot-order requirements documented in comments; errors in device ID/rev/bus matching or country-code tables silently change runtime behavior.
