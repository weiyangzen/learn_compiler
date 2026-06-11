# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_config.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_config.h`
Purpose: public prototypes for Gen4 config helpers. Important symbols: `adf_gen4_dev_config()`, `adf_gen4_cfg_dev_init()`, and the three service-specific config helpers. Dependencies: `adf_accel_devices.h`. Integration role: lets other Gen4 setup code reuse either full config or individual service configuration routines. Risks/study notes: exported helper granularity suggests some callers may bypass the top-level switch.
