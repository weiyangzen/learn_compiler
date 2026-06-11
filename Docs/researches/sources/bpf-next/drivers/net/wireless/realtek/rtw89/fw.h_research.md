# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/fw.h

Source group: `group-002893-9d467752e574`
Grouped report: `Docs/researches/groups/group-002893-9d467752e574_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/fw.h`

- Purpose: this header is the `rtw89` firmware contract. It defines the on-wire/on-buffer ABI between host driver and Realtek firmware: firmware download metadata, H2C/C2H message formats, bitfield encodings, wait-condition tags, firmware element containers, and the exported driver-side helpers used to build or parse those messages.

- Important symbols/configuration:
  - Firmware download and image layout: `enum rtw89_fw_dl_status`, `struct rtw89_fw_bin_info`, `struct rtw89_fw_hdr[_v1]`, `struct rtw89_fw_hdr_section[_v1]`, dynamic-header types, MSS pool types, `FWDL_*` limits, `rtw89_compat_fw_hdr_ver_code()`, `rtw89_fw_get_filename()`.
  - Register-message path: `rtw89_mac_h2c_info`, `rtw89_mac_c2h_info`, `enum rtw89_mac_h2c_type`, `enum rtw89_mac_c2h_type`, plus `*_HDR_*` masks for small register-based H2C/C2H exchanges.
  - Main H2C/C2H framing: `H2C_HEADER_LEN`, `struct fwcmd_hdr`, `struct rtw89_c2h_hdr`, header masks such as `H2C_HDR_CAT/CLASS/FUNC/H2C_SEQ` and `RTW89_C2H_HDR_W0_*`. These are the core protocol selectors.
  - Feature domains are grouped by class/function IDs and paired payload structs:
    - Rate adaptation / CMAC tables: `struct rtw89_h2c_ra`, `struct rtw89_h2c_ra_v1`, very large `SET_CMC_TBL_*` helpers, `rtw89_h2c_cctlinfo_ud_g7`, `rtw89_h2c_cctlinfo_ud_be`.
    - Beacon / join / role management: `rtw89_h2c_bcn_upd[_be]`, `rtw89_h2c_join[_v1]`, `rtw89_h2c_role_maintain`.
    - Scan offload: AX/BE channel element structs, `rtw89_h2c_scanofld`, `rtw89_h2c_scanofld_be`, related enums for notify/status/type, and wait macros like `RTW89_SCANOFLD_*`.
    - Power save / WOWLAN: LPS parameter setters, `rtw89_h2c_wow_global`, wakeup CAM/payload CAM/GTK offload/NLO structs, AOAC report struct.
    - BA CAM, MACID pause, EDCA, packet offload, beacon filter, tx duty, TRX protect.
    - Advanced multi-link/channel scheduling: MCC, MLO, MRC request and report structs/macros.
    - Bluetooth coexistence: `rtw89_h2c_cx*` headers/payloads and many `RTW89_SET_FWCMD_CX*` helpers.
    - RF offload / calibration: TSSI, IQK, DPK, DACK, RXDCK, TAS, TXIQK, CIM3K H2C structs and matching RF C2H report layouts.
  - Firmware element packaging: `enum rtw89_fw_element_id`, `struct rtw89_fw_element_hdr`, tx-power/regulatory entry structs, and masks listing “needed” firmware elements for AX/BE chips.

- Dependencies visible in this file:
  - Direct include: `"core.h"`, which must supply central driver types like `struct rtw89_dev`, chip ops, link/station/vif types, RF/BW enums, and many constants such as `RTW89_PHY_NUM`.
  - Heavy kernel dependency surface: `__le32/__le16`, `BIT`, `GENMASK`, `FIELD_GET/PREP`, `list_head`, `sk_buff`, `work_struct`, `wiphy_work`, `static_assert`, `memcpy`, `snprintf`, `__packed`, `DECLARE_FLEX_ARRAY`, `__counted_by`.
  - The inline setters depend on endian-aware helpers like `le32p_replace_bits()`, `le16p_replace_bits()`, `u8p_replace_bits()`, and parse helpers like `le32_get_bits()`.

- Integration role:
  - This header sits at the boundary between generic driver logic and chip-specific firmware behavior. Most exported functions take `struct rtw89_dev *` and dispatch into chip ops or build protocol packets to firmware.
  - The inline wrappers at the end (`rtw89_chip_h2c_*`) show the layering: common call sites use stable helpers, while actual CMAC/DMAC/beacon/BA CAM implementations can vary per chip generation through `chip->ops`.
  - Versioning is explicit and pervasive: AX vs BE, `v0/v1/v2/v3`, `G7`, “BE”, and compatibility between legacy firmware headers and multi-firmware (`mfw`) headers. This file is therefore a compatibility hub, not just a plain declaration file.

- Risks / maintenance concerns:
  - ABI fragility is the main risk. Nearly every payload is `__packed` and controlled by literal bit positions; any field reordering or size drift can break firmware interoperability silently.
  - There are many versioned near-duplicates (`*_v1`, `*_be`, `*_g7`) with slightly different masks. Using the wrong struct/mask pair for a chip generation is an easy regression source.
  - Several comments explicitly warn about compatibility, e.g. “don’t insert new in the mid” for power/regulatory entries. These are binary blob formats, not normal C structs.
  - Flexible-array layouts are sometimes only documented in comments rather than type-safe structure composition, e.g. scan/MRC and LPS report payloads. Parsing mistakes here can become bounds or alignment bugs.
  - Magic sizes and counts are widespread (`RTW89_H2C_MAX_SIZE`, page counts, scan list limits, backtrace sizes, RF page size). Callers must keep allocation and firmware expectations synchronized.
  - Visible duplication exists in function prototypes for `rtw89_fw_h2c_wow_global()` and `rtw89_fw_h2c_wow_wakeup_ctrl()`. Harmless in C headers, but a sign that this file is large enough to accumulate maintenance noise.

- Study notes:
  - Read this file by protocol layer, not top-to-bottom: start with H2C/C2H header macros, then one feature class at a time (`FW INFO`, `WOW`, `PS`, `FW OFLD`, `BA CAM`, `MCC/MLO/MRC`, `OUTSRC RF`).
  - Treat the `SET_*` inline functions as the authoritative packing spec. They reveal exact word offsets and masks more clearly than the struct names alone.
  - The wait-condition macros (`RTW89_*_WAIT_COND`) are important for understanding async completion routing between sent H2Cs and returned C2Hs.
  - Chip-generation branching is a recurring theme. When studying any caller, check whether it uses base, `G7`, or `BE` variants before assuming a field layout.
  - The end-of-file prototypes are a useful roadmap of the implementation units elsewhere in the driver: firmware lifecycle, H2C builders, scan offload, RFK offload, coexistence, MLO/MRC/MCC, and WoWLAN.
