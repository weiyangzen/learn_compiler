# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/firmware.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/firmware.c`
- Purpose: asynchronous firmware/NVRAM request pipeline, board-specific filename selection, NVRAM parsing/normalization, and multi-device PCIe NVRAM stripping.
- Important symbols: `struct nvram_parser` and the state-machine helpers normalize NVRAM into NUL-separated `key=value` entries plus a Broadcom length token; `brcmf_fw_nvram_strip()` adds default `boardrev` and optionally overrides `macaddr` from platform MAC; `brcmf_fw_get_firmwares()` drives async requests with board-type fallbacks; `brcmf_fw_alloc_request()` maps chip/revision to concrete paths.
- Dependencies: Linux firmware API, EFI and bcm47xx NVRAM fallbacks, global firmware path from `brcmf_mp_global`, chip naming from `chip.h`, and board-type hints from `common.c`/DMI/ACPI/OF.
- Integration role: sits between chip detection and bus-specific firmware boot, packaging all needed artifacts into `struct brcmf_fw_request`.
- Risks/study notes: NVRAM stripping has two PCIe multi-device formats and silently returns no NVRAM if matching fails; parser accepts broad printable ASCII and strips comments/blank lines but will truncate on `BRCMF_FW_MAX_NVRAM_SIZE`. Async callbacks free the whole request on failure, so ownership is subtle.
