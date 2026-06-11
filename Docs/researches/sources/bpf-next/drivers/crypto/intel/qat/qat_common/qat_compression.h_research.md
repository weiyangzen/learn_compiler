# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_compression.h

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_compression.h`
- Purpose: shared declarations for QAT compression instances.
- Important symbols: `struct qat_compression_instance` bundles TX/RX rings, owning `adf_accel_dev`, per-instance backlog, refcount, and shared `dc_data`; `QAT_COMP_MAX_SKID` defines the overflow buffer size.
- Dependencies: ADF device structures and `qat_algs_send.h` for `struct qat_instance_backlog`.
- Integration role: used by the compression service and by higher-level compression algorithm code that needs an instance plus the shared overflow buffer.
- Risks: `adf_hw_dev_has_compression()` relies on inverted semantics of `accel_capabilities_mask`; extended algorithm support like ZSTD/LZ4S is not handled here and is checked separately in `.c`.
- Study notes: `state` exists but is not used in the visible code; look elsewhere before assuming any state machine.
