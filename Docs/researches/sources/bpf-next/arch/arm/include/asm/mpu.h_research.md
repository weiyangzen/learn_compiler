# Research: sources/bpf-next/arch/arm/include/asm/mpu.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/mpu.h`
Purpose: register definitions and region bookkeeping for ARM PMSAv7/PMSAv8 MPU-backed kernels. Key symbols/config: MPUIR/MMFR encodings, region attribute bits, alignment/min-size constants, fixed region IDs, `MPU_MAX_REGIONS`, `struct mpu_rgn`, `struct mpu_rgn_info`, global `mpu_rgn_info`, and setup hooks `pmsav7_*`/`pmsav8_*`. Dependencies/integration: used by MPU boot/setup code, especially nommu/M-class style memory protection. Risks/study notes: attribute encodings differ sharply between PMSAv7 and PMSAv8, so the unions matter; several constants are config-sensitive (`CONFIG_SMP`, `CONFIG_CPU_V7M`).
