# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/qsfp.h

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/qsfp.h`
- Purpose: QSFP constants, address map definitions, feature-detection macros, per-port QSFP cache state, and public function declarations.
- Important symbols/config: page and boundary constants (`QSFP_PAGESIZE`, `QSFP_RW_BOUNDARY`, `QSFP_MAX_NUM_PAGES`), byte offsets into QSFP memory, technology/power macros (`QSFP_IS_ACTIVE`, `QSFP_IS_CU`, `QSFP_OUI`, `get_qsfp_power_class()` contract), and `struct qsfp_data` with cache bytes, flags, lock, and work item.
- Dependencies/integration: shared by `qsfp.c` and tuning code in `platform.c`. The offset macros are effectively the driver’s local schema for SFF-8636 fields.
- Risks: many policy decisions elsewhere depend on these byte offsets and technology-classification macros, so mistakes here would misclassify cables or write the wrong QSFP fields.
- Study notes: this header is the quickest way to understand which QSFP bytes the driver considers operationally important: power class, bitrate, EQ/CDR capability, attenuation, vendor identity, and dynamic monitor ranges.
