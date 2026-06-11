# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_tl.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_tl.h`
Purpose: defines the Gen4 telemetry memory layout written by firmware/device. Important symbols: computation constants, max slices/ring pairs, `struct adf_gen4_tl_slice_data_regs`, `struct adf_gen4_tl_device_data_regs`, `struct adf_gen4_tl_ring_pair_data_regs`, `struct adf_gen4_tl_layout`, and size/offset macros. Dependencies: fixed-width Linux types and optional debugfs init hook. Integration role: binary layout contract for telemetry shared memory and offset calculations in `adf_gen4_tl.c`. Risks/study notes: this is ABI-sensitive; field order, sizes, and padding directly affect offset macros and telemetry decoding.
