# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ucode_loader.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ucode_loader.h`
- Purpose: declares the firmware/init-data container and loader/free helpers.
- Key symbols: firmware size bounds `MIN_FW_SIZE` / `MAX_FW_SIZE`, `UCODE_LOADER_API_VER`, and `struct brcms_ucode` with init tables and firmware blobs for LCN and N PHY variants.
- Dependencies/integration: includes `types.h` for forward declarations; shared by code that consumes initialized microcode tables and the loader backend.
- Risks/study notes: the struct mixes different element types (`struct d11init *`, `__le32 *`, `u32 *`, `size_t`), so correct interpretation depends entirely on field-specific conventions from the loader.
