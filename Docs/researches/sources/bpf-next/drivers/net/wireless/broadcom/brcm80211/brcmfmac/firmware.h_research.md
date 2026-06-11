# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/firmware.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/firmware.h`
- Purpose: firmware mapping/request data structures and helper macros.
- Important symbols: `struct brcmf_firmware_mapping`, `struct brcmf_fw_item`, `struct brcmf_fw_request`, `struct brcmf_fw_name`; macros `BRCMF_FW_DEF`, `BRCMF_FW_CLM_DEF`, and `BRCMF_FW_ENTRY` build firmware tables and `MODULE_FIRMWARE` declarations.
- Dependencies: consumed by bus implementations and `firmware.c`.
- Integration role: standardizes how chip-specific firmware tables are described and how request bundles are handed to the async loader.
- Risks/study notes: `board_types` allows multiple fallback names; request consumers must understand ownership of binary firmware vs allocated NVRAM blobs.
