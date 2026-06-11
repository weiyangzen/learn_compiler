# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/fwdesc.h

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/fwdesc.h`
- Purpose: defines the firmware descriptor format embedded in firmware images and the feature-bit vocabulary interpreted by `fw.c`.
- `enum carl9170fw_feature_list` lists capability bits such as miniboot, USB stream modes, PHY/CAM commands, CAB queuing, PSM, RX filter, WoL, HW counters, BA filter, and byte-write support.
- Descriptor types are identified by 4-byte magics (`OTAR`, `MOTD`, `CHK`, `TXSQ`, `LAST`, etc.). Each descriptor begins with `struct carl9170fw_desc_head`, followed by a type-specific packed body such as `carl9170fw_otus_desc`, `carl9170fw_motd_desc`, `carl9170fw_chk_desc`, or `carl9170fw_txsq_desc`.
- Helper macros/inlines are important integration points: `carl9170fw_for_each_hdr`, `CHECK_HDR_VERSION`, `carl9170fw_supports()`, `carl9170fw_desc_cmp()`, and `carl9170fw_size_check()`. `fw.c` relies on these for safe scanning and compatibility checks.
- The date encoding helpers (`CARL9170FW_SET_*` / `GET_*`) and `MOTD` descriptor support version reporting to userspace via kernel logs and `wiphy->fw_version`.
- Risks: `CARL9170FW_LAST_DESC_SIZE` is defined as `sizeof(struct carl9170fw_fix_desc)` rather than `sizeof(struct carl9170fw_last_desc)`. `fw.c` uses that constant during verification; it may be intentional minimum-size reuse, but it is a point worth auditing.
