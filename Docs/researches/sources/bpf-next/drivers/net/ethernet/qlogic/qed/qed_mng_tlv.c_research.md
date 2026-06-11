# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mng_tlv.c

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mng_tlv.c`
- Purpose: decodes MFW TLV requests from shared memory, classifies them by protocol group, fills requested values from driver-maintained telemetry/state, and writes the updated TLV buffer back before sending `DRV_MSG_CODE_GET_TLV_DONE`.
- Important symbols: `TLV_TYPE/LENGTH/FLAGS` byte macros; `struct qed_tlv_parsed_buf` scratch/value carrier; group classifier `qed_mfw_get_tlv_group()`; per-group extractors `qed_mfw_get_gen_tlv_value()`, `_eth_`, `_fcoe_`, `_iscsi_`; formatter `qed_mfw_get_tlv_time_value()`; orchestration in `qed_mfw_update_tlvs()` and `qed_mfw_process_tlv_req()`.
- Dependencies: relies on `qed_mfw_fill_tlv_data()` to populate a `union qed_mfw_tlv_data`, MCP shared-memory layout (`public_global`, `SECTION_*` macros), endian helpers, `qed_rd/qed_wr`, and MCP command transport.
- Integration role: this is the driver side of a firmware-management telemetry ABI. It bridges firmware TLV requests to personality-specific driver stats and status, with explicit filtering for ETH/FCoE/iSCSI personalities before updating the shared buffer.
- Risks: `qed_mfw_get_tlv_group()` uses `*tlv_group = QED_MFW_TLV_FCOE` for FCoE while other cases use `|=`, so a mixed TLV request can lose previously discovered groups if an FCoE TLV is encountered later. TLV walking trusts `tlv_length` from the shared buffer and does not visibly validate malformed lengths against `size`. `qed_mfw_get_tlv_time_value()` mutates the source time fields while “sanitizing” them and encodes variable-width decimal fields into a fixed 14-byte string, which is compact but ambiguous.
- Study notes: the code distinguishes wire/storage endianness carefully: it reads 32-bit words from MCP, converts big-endian to CPU, edits in little-endian TLV layout, then converts back on write. Many TLVs are presence-gated by `*_set` flags, so “not available” is represented by leaving the TLV unchanged.
