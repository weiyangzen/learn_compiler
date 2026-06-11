# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/Makefile

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/Makefile`
Top-level common QAT core build map. It defines `intel_qat.o`, sets the default symbol namespace to `CRYPTO_QAT`, and conditionally adds debugfs, SR-IOV, and error-injection objects. This file shows the subsystem boundaries: common device/core logic, per-generation helpers, crypto/compression algorithm glue, PM/RAS/telemetry, and user control. Study note: `adf_gen6_shared.o`, `adf_gen6_ras.o`, and gen6 debugfs pieces are integrated into the shared core, not a standalone gen6 library.
