# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/acpi.h

Source group: `group-002889-6ab52ce2dbde`
Grouped report: `Docs/researches/groups/group-002889-6ab52ce2dbde_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/acpi.h`
- Purpose: declares the ACPI-facing data model for `rtw89`, covering DSM function IDs, per-feature policy payloads, RTAG results, and SAR/geo-SAR table formats. This is mostly an ABI/layout header rather than logic.
- Important symbols/configuration: `enum rtw89_acpi_dsm_func` names the firmware/ACPI DSM operations; `struct rtw89_acpi_dsm_result` is a tagged-by-caller union for scalar vs policy payloads; SAR support is split by CID/revision (`rtw89_acpi_sar_cid`, `rtw89_acpi_sar_rev`) and by antenna table shape (`std` vs `sml`, legacy vs `has_6ghz`). `RTW89_ACPI_SAR_SIZE_OF()` and `RTW89_ACPI_GEO_SAR_SIZE_OF()` enforce packed-structure size fit in `u8`.
- Dependencies: includes `core.h` for driver types/constants such as `RTW89_ANT_GAIN_CHAIN_NUM`, `RTW89_ACPI_SAR_SUBBAND_NR_*`, `enum rtw89_rf_path`, `enum rtw89_regulation_type`, and SAR entry structs. Uses kernel helpers/macros like `BIT`, `BUILD_BUG_ON_ZERO`, `U8_MAX`, `__packed`, `__counted_by`, and little-endian integer types.
- Integration role: exported prototypes (`rtw89_acpi_evaluate_dsm`, `..._rtag`, `..._sar`, `..._dynamic_sar_indicator`) show this header feeds runtime policy discovery for 6 GHz enablement, TAS, reg rules, antenna gain, and SAR power constraints that other PHY/regulatory code will consume.
- Risks and study notes: many payload structs are packed flexible-array wire formats, so parsing correctness depends on exact revision/signature/length validation elsewhere. `rtw89_acpi_dsm_result` explicitly transfers ownership for some union members, so callers must free the returned policy object correctly. Good follow-up is to inspect the implementation of the evaluator functions and the SAR handler tables to see how revisions/CIDs are matched and normalized.
