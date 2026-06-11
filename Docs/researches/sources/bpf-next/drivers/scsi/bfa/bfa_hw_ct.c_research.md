# Research: sources/bpf-next/drivers/scsi/bfa/bfa_hw_ct.c

Source group: `group-003185-fcc76dcd0b97`
Grouped report: `Docs/researches/groups/group-003185-fcc76dcd0b97_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_hw_ct.c`
- Purpose: Catapult/Catapult2 variant of the interrupt/register abstraction used by IOCFC.
- Important symbols/configuration: `bfa_hwct_reginit()` and `bfa_hwct2_reginit()` map different interrupt registers; `bfa_hwct_reqq_ack()` and `bfa_hwct_rspq_ack()` use queue-control register read/write acks on CT, while `bfa_hwct2_rspq_ack()` only updates CI on CT2; `bfa_hwct_msix_getvecs()` exposes `BFI_MSIX_CT_MAX` vectors.
- Dependencies: same shared headers as Crossbow, but the ack path depends on CT/CT2-specific queue-control registers in `bfa_iocfc_regs_s`.
- Integration role: provides the Catapult-family implementation behind the same hardware-interface hooks used by the IOC/IOCFC core. `bfa_hwct_isr_mode_set()` delegates MSI-X mode toggling to `bfa_ioc_isr_mode_set()`, unlike Crossbow’s direct callback swapping.
- Risks: CT and CT2 have subtly different rspq ack semantics; selecting the wrong hwif would break interrupt completion flow. As in Crossbow, handler installation assumes either one vector or the full platform-defined count.
- Study notes: the main thing to remember is that CT needs explicit queue-control ack writes, while CT2 largely reduces rspq ack to CI updates. That difference matters when tracing lost interrupts or queue stalls.
