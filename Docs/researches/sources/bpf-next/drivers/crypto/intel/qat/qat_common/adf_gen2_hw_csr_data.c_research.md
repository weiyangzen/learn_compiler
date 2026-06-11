# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_csr_data.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_csr_data.c`
Purpose: builds a Gen2-specific `adf_hw_csr_ops` vtable by wrapping CSR macros in function pointers. Important symbols: local readers/writers like `read_csr_ring_head()`, `write_csr_int_col_ctl()`, and exported `adf_gen2_init_hw_csr_ops()`. Dependencies: macro definitions from `adf_gen2_hw_csr_data.h` and the `adf_hw_csr_ops` structure. Integration role: abstracts register access so higher transport code can operate through uniform ops instead of direct macro selection. Risks/study notes: logic is intentionally thin; correctness depends almost entirely on the macros and register layout in the header.
