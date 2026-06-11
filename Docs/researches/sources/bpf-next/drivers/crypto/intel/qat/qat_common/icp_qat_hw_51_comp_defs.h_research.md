# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_51_comp_defs.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_51_comp_defs.h`
Defines 5.1 compression/decompression CSR bitfields, enums, and defaults. Compared with the 2.0 defs, this version exposes more ZSTD- and internal-control-related fields and uses `GENMASK()`-style masks.

Integration role is the same as the 2.0 defs header. Risks/study notes: some enums share values or look redundant, e.g. `LEVEL_9` and `LEVEL_10` both map to `0x4`, so consumers should not assume semantic uniqueness from enum names alone.
