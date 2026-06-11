# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_mbx.h

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_mbx.h`
Purpose: mailbox public header. Important symbols: `nitrox_mbox_init`, `nitrox_mbox_cleanup`, `nitrox_pf2vf_mbox_handler`. Dependencies/integration: consumed by SR-IOV and ISR-side code to wire mailbox lifecycle and interrupt handling. Study note: intentionally tiny; semantics live entirely in `nitrox_mbx.c`.
