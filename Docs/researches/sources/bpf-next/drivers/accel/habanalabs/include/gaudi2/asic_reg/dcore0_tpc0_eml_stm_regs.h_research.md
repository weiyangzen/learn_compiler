# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_stm_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_stm_regs.h`
- Purpose: System Trace Macrocell register map for software/hardware trace emission.
- Important symbols: DMA trace controls, hardware event enable/trigger/status registers, stimulus-port control, timing/sync/feature registers, integration ATB registers, and CoreSight lock/auth/ID space.
- Dependencies/integration: provides a programmable trace source that can feed the funnel/ETF path; likely used for firmware or low-level driver tracepoints.
- Risks/study notes: STM blocks are rich in side effects and often require enable sequences; without bitfields in this file, consumers must rely on a separate spec to avoid clobbering unrelated trace modes.
