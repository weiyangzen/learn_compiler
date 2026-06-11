# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_admin_defs.h

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_admin_defs.h`
- Purpose: hardware/admin-queue ABI definition file for ENA devices.
- Important symbols: admin opcodes/status enums, feature/capability IDs, RSS/LLQ/PHC/AENQ enums, and the full set of AQ/ACQ descriptor structures such as `ena_admin_aq_entry`, `ena_admin_get_feat_resp`, `ena_admin_feature_llq_desc`, `ena_admin_phc_resp`.
- Dependencies: `BIT`, `GENMASK`, and `struct ena_common_mem_addr` from `ena_common_defs.h`.
- Integration role: this header is the contract consumed by `ena_com.c` for constructing admin commands and decoding device responses; it is effectively wire-format/firmware ABI.
- Risks: layout stability is critical; any field/bit mismatch breaks device communication. Many structures carry packed protocol semantics without explicit `__packed`, relying on natural layout, so source-level changes must preserve exact alignment/order.
- Study notes: start with `ena_admin_aq_feature_id`, `ena_admin_aq_caps_id`, and the `*_MASK` macros, then map them to the helpers in `ena_com.c` that submit `GET_FEATURE`, `SET_FEATURE`, and `GET_STATS`.
