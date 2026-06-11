# Research: sources/bpf-next/drivers/hwmon/ltq-cputemp.c

Source group: `group-001889-ad9c1a6787cd`
Grouped report: `Docs/researches/groups/group-001889-ad9c1a6787cd_research.md`

## `sources/bpf-next/drivers/hwmon/ltq-cputemp.c`
- Purpose: platform hwmon driver for the Lantiq VR9 v1.2 CPU temperature sensor.
- Important symbols: `CGU_GPHY1_CR` register access via SoC helpers `ltq_cgu_r32/w32`; `ltq_cputemp_enable()` powers sensor logic, `ltq_read()` decodes raw temperature with fixed `-38.0C` baseline and 0.5C steps.
- Dependencies: Lantiq SoC-specific register API from `<lantiq_soc.h>`.
- Integration role: very small platform driver registering one temperature input and `HWMON_C_REGISTER_TZ`.
- Risks: hardware-specific to `SOC_TYPE_VR9_2`; driver hard-fails elsewhere. No concurrency/locking because access is trivial MMIO-like helper calls.
- Study notes: this file is a good example of a SoC-local hwmon source rather than a generic bus-attached chip.
