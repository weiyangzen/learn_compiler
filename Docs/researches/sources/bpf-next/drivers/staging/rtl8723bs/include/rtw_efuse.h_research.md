# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_efuse.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_efuse.h`
- Purpose/role: efuse access/shadowing API and data structures. It defines efuse type/query IDs, header helpers (`EXT_HEADER`, `ALL_WORDS_DISABLED`), `struct pgpkt_struct`, `struct efuse_hal`, and functions for byte reads, shadow map updates, and loading PG/MAC data from files.
- Risks/study: efuse handling is calibration/configuration-critical and size-constrained. The split between real/fake Wi-Fi and BT efuse maps suggests test or file-backed override paths; verify which paths are compiled and used before changing storage sizes.
