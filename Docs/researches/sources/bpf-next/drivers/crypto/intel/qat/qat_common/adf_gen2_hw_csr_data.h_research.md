# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_csr_data.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_csr_data.h`
Purpose: defines Gen2 ETR/CSR register offsets, interrupt masks, and access macros. Important symbols: register offsets like `ADF_RING_CSR_RING_HEAD`, address encoders like `BUILD_RING_BASE_ADDR`, and read/write macros for ring base/head/tail, interrupt source select, coalescing, and arbitration enable. Dependencies: `ADF_CSR_RD/WR` primitives and `adf_accel_devices.h`. Integration role: this is the ABI-facing hardware map consumed by `adf_gen2_init_hw_csr_ops()`. Risks/study notes: `BUILD_RING_BASE_ADDR()` shifts by `size`, so ring-size encoding semantics matter; `WRITE_CSR_RING_BASE` manually splits 64-bit DMA addresses, which is easy to break if register layout changes.
