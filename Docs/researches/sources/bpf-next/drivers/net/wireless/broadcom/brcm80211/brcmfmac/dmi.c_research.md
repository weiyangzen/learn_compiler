# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/dmi.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/dmi.c`
- Purpose: DMI-based board-type selection for devices whose firmware/NVRAM naming cannot be derived reliably from generic DMI strings.
- Important symbols: `struct brcmf_dmi_data`, the sorted `dmi_platform_data[]` quirk table, and `brcmf_dmi_probe()` which first consults the quirk table and otherwise falls back to `sys_vendor-product_name`.
- Dependencies: Linux DMI APIs, Broadcom chip ID constants, and `struct brcmf_mp_device` from `common.h`.
- Integration role: feeds `settings->board_type`, which firmware path construction later uses for board-specific firmware/NVRAM variants.
- Risks/study notes: fallback uses a static global buffer `dmi_board_type`, so it is shared across devices; the file assumes DMI data never changes, which is reasonable for platform firmware identity.
