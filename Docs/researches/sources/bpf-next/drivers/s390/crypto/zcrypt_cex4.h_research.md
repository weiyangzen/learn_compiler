# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_cex4.h

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_cex4.h`
Purpose: tiny public header for CEX4 driver lifecycle. Important symbols: `zcrypt_cex4_init`, `zcrypt_cex4_exit`. Dependencies/integration: consumed by broader zcrypt module initialization code outside the prompt. Risks/study notes: minimal surface; real behavior lives entirely in the `.c`.
