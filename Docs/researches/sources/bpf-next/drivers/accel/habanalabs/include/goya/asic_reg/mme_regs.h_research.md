# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_regs.h`
Primary register-offset map for the live MME engine. It exposes architectural address/header/state registers, A/B/C ROI and stride arrays, sync-object and execution control registers, debug-memory access, credit/tuning registers for internal subblocks, interrupt/status registers, and four complete shadow register banks that mirror most of the live architectural programming model.

This file is the address companion to `mme_masks.h`; together they define the software-visible ABI for programming the Goya MME core. Integration role is central in any driver path that sets up MME execution, manages shadow contexts, or inspects/debugs hardware state. Risks: the block is large and highly structured, so off-by-one indexing into repeated ROI/stride registers is a real maintenance hazard; shadow/live register confusion could cause stale or unintended execution state. Study note: the consistent replicated layout for `SHADOW_0..3` makes the live-vs-shadow relationship a key concept to understand before reading any higher-level driver code.
