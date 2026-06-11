# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/common.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/common.h`
- Purpose: declarations for common module parameters, per-device configuration, and pre-init helpers.
- Important symbols: `struct brcmf_mp_global_t` holds only alternate firmware path; `struct brcmf_mp_device` carries runtime knobs like P2P enable, feature mask, flow-control mode, roamoff, IAPP toggle, board metadata, optional calibration blob, and bus-specific SDIO settings.
- Dependencies: includes Linux platform-data definition `linux/platform_data/brcmfmac.h` and `fwil_types.h`; optional DMI/ACPI probe hooks collapse to no-ops when configs are disabled.
- Integration role: shared contract between `common.c`, bus code, firmware selection, and cfg80211 setup.
- Risks/study notes: comments mention “Only SDIO at the mmoment”, matching the visible union shape; future buses would have to extend this ABI carefully.
