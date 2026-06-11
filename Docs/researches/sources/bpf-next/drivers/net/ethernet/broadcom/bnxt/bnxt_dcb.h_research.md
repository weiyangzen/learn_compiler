# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dcb.h

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dcb.h`
- Purpose: small companion header for DCB support types, queue-profile helpers, and exported init/free entry points.
- Important symbols/configuration: `struct bnxt_dcb` caches `max_tc`, `ieee_pfc`, `ieee_ets`, `dcbx_cap`, `default_pri`; `struct bnxt_cos2bw_cfg` mirrors firmware queue bandwidth config layout; `struct bnxt_dscp2pri_entry` is the one-entry DMA payload for DSCP mapping; helpers `BNXT_LLQ()` and `BNXT_CNPQ()` classify queue service profiles; `HWRM_STRUCT_DATA_SUBTYPE_HOST_OPERATIONAL` names the structured-data subtype.
- Dependencies: depends on `net/dcbnl.h` plus Broadcom HSI queue profile constants.
- Integration role: keeps the firmware payload layouts and queue-profile predicates shared between `bnxt_dcb.c` and the rest of the driver.
- Risks: `struct bnxt_cos2bw_cfg` is layout-sensitive because it is copied directly into HWRM request fields; wrong packing or field interpretation would corrupt queue bandwidth programming.
- Study notes: this file is mostly an ABI shim; the only nontrivial semantics are the queue-profile macros used during PFC-driven remapping.
