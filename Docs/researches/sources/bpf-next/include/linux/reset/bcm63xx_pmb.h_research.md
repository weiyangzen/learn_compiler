# Research: sources/bpf-next/include/linux/reset/bcm63xx_pmb.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/reset/bcm63xx_pmb.h`
Purpose: low-level shared PMB access helpers for Broadcom BCM63xx reset/SMP code. Important symbols are PMB register offsets/bitfields and the inline helpers `__bpcm_do_op()`, `bpcm_rd()`, and `bpcm_wr()`, which poll a hardware mailbox-like interface using `readl()`, `writel()`, and `udelay()`. Integration role is a tiny hardware transport layer for code that needs to read/write BPCM registers over PMB. Risks: fixed timeout loop, direct polling in microsecond delay context, and raw shifting of `off >> 2` all make call-site correctness important.
