# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_csr_data.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_csr_data.h`
Purpose: declares the Gen4 ETR CSR layout, access macros, and telemetry-related register offsets for ring banks. Important symbols: `ADF_RING_CSR_ADDR_OFFSET`, `ADF_RING_BUNDLE_SIZE`, stat/interrupt offsets, `BUILD_RING_BASE_ADDR`, `READ/WRITE_CSR_*` macros, and inline `read_base()`. Dependencies: `ADF_CSR_RD/WR`, `lower_32_bits`, `upper_32_bits`, and `adf_accel_devices.h`. Integration role: authoritative Gen4 ring-register mapping consumed by CSR ops and ring-management logic. Risks/study notes: unlike Gen2, most accesses add `ADF_RING_CSR_ADDR_OFFSET`; `READ_CSR_RING_BASE` uses a bespoke helper because LBASE/UBASE are not contiguous, a detail easy to miss in future refactors.
