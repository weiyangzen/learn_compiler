# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_tl_debugfs.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_tl_debugfs.h`
Purpose/role: telemetry debugfs counter names, offset macros, counter-type enums, and counter descriptor structs. Important symbols: `ADF_TL_*_REG_OFF` macros, `enum adf_tl_counter_type`, `struct adf_tl_dbg_counter`, `struct adf_tl_dbg_aggr_values`, and the debugfs add/remove prototypes.
Dependencies/integration: used by GEN-specific counter tables and the generic debugfs rendering code. Risks/study notes: the offset macros encode C struct layout directly into DMA-buffer offsets, making this another ABI-sensitive layer between firmware-written memory and host parsing.
