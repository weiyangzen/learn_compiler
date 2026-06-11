# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_tl.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_tl.c`
Purpose: registers Gen4 telemetry layout metadata and debug counter descriptors for device, slice, and ring-pair counters. Important symbols: `dev_counters`, `sl_util_counters`, `sl_exec_counters`, `rp_counters`, macros that derive offsets from the layout, and `adf_gen4_init_tl_data()`. Dependencies: telemetry/debugfs abstractions from `adf_telemetry.h` and `adf_tl_debugfs.h`, plus layout constants from `adf_gen4_tl.h`. Integration role: binds hardware-populated telemetry memory layout to human-readable counter names/types for debug consumers. Risks/study notes: no runtime logic here; correctness is offset-schema correctness.
