# Research: sources/bpf-next/drivers/dma/bestcomm/bestcomm.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bestcomm/bestcomm.c`
- Purpose: Core BestComm engine driver for MPC52xx: owns global engine state, task allocation, microcode loading, initiator patching, SRAM-backed descriptor tables, and OF probe/remove.
- Key symbols/config: `bcom_task_alloc()/free()` manage task numbers, IRQ mappings, BD SRAM, and private storage; `bcom_load_image()` validates `BCOM_TASK_MAGIC`, allocates descriptor SRAM on first load, and copies descriptor/VAR/INC blocks; `bcom_engine_init()` allocates TDT/context/VAR/FDT SRAM zones and programs hardware base registers.
- Dependencies/integration/risk: depends on the SRAM allocator, OF resources, `mpc52xx_sdma` register layout, and many inline BestComm helpers/macros; important integration role is exporting `bcom_eng` and generic task lifecycle APIs used by ATA/FEC/GenBD task drivers; risks are global singleton state, heavy reliance on microcode ABI, and direct register programming with minimal recovery if SRAM or OF setup is wrong.
