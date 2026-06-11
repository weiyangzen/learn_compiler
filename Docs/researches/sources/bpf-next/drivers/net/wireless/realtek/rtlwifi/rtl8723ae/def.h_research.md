# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/def.h

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/def.h`
Purpose: RTL8723AE chipset definitions for silicon versioning, RF topology, descriptor queue/rate enums, and a few wire-format structs.

Important symbols/configuration:
- Version/cut decoding macros: `GET_CVID_*`, `IS_8723_SERIES`, `IS_1T1R`, `IS_VENDOR_8723A_B_CUT`.
- Power/RF/interface enums: `rf_optype`, `rf_power_state`, `power_policy_config`, `interface_select_pci`.
- Descriptor queue selectors (`QSLT_*`) and rate enumeration (`DESC92C_*`) form a hardware/firmware ABI.
- `struct phy_sts_cck_8723e_t` and `struct h2c_cmd_8723e` define small packet/command layouts.

Dependencies: depends on `BIT()` and standard rtlwifi/kernel types.

Integration role: shared semantic vocabulary across PHY, DM, FW, and BT coexistence code.

Risks:
- Many bitfield/version macros assume exact encoding of `rtlhal->version`; misuse would mis-detect silicon capabilities.
- Rate enum naming uses `92C` prefixes in a 8723AE driver, reflecting code reuse and potential confusion.

Study notes: this header is the best map for version-based conditionals in the 8723AE code.
