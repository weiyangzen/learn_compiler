# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_20_comp_defs.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_20_comp_defs.h`
Enumerates bit positions, masks, defaults, and enums for QAT 2.0 compression/decompression CSR fields. It is purely definitional but essential to keep the builder helpers readable and type-safe.

Important content includes search depth, format, HBS/LBMS, token fusion, EDMM, and decompression speculative decoder controls. Study notes: default-value macros are abundant and likely intended for higher-level presets; this file is effectively hardware spec transcription.
