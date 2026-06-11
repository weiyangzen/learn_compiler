# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_20_comp.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_20_comp.h`
Generation-2.0 compression/decompression CSR builder helpers. It provides typed config structs and inline builders that pack fields using definitions from `icp_qat_hw_20_comp_defs.h`, then `swab32()` the result for hardware layout.

Integration is as a convenience layer for constructing compression CSR words elsewhere. Study note: the explicit byte-swap is generation-specific and easy to miss when comparing with later `51` builders that do not swap.
