# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/efuse.h

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/efuse.h`
- Purpose: efuse-related constants, bitfield extractors, and public prototypes.
- Important symbols: hardware-capability constants (`EFUSE_HW_CAP_PTCL_VHT`, `EFUSE_HW_CAP_SUPP_BW80`, etc.), `EFUSE_READ_FAIL`, and `GET_EFUSE_HW_CAP_*` macros that read little-endian fields from the raw efuse capability blob.
- Dependencies: relies on `le32_get_bits`, `GENMASK`, and the raw byte layout of the hardware capability structure.
- Integration role: shared contract between generic efuse code and chip-specific efuse consumers.
- Risks/study notes: `GET_EFUSE_HW_CAP_*` macros do pointer arithmetic on `(__le32 *)`; callers must pass a correctly aligned/raw capability buffer matching the expected on-wire layout.
