# Research: sources/bpf-next/drivers/scsi/bfa/bfa_core.c

Source group: `group-003182-bbbc424da1df`
Grouped report: `Docs/researches/groups/group-003182-bbbc424da1df_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_core.c`
- Purpose: implements the BFA core runtime: trace sink, common module attach helpers, IOCFC finite-state machine, interrupt handling, DMA memory claiming, firmware config exchange, submodule start/disable sequencing, completion queue processing, and a small FAA control path.
- Important symbols/config: `bfa_isrs[]` dispatches response queue messages by firmware message class; `bfa_mbox_isrs[]` dispatches mailbox classes; the IOCFC FSM states (`stopped`, `initing`, `dconf_read`, `init_cfg_wait`, `operational`, `failed`, etc.) govern attach/start/enable/disable behavior; defaults like `DEF_CFG_NUM_CQS`, `DEF_CFG_NUM_REQQ_ELEMS`, `DEF_CFG_NUM_RSPQ_ELEMS` define compiled-in resource sizing.
- Dependencies: uses the abstractions declared in `bfa.h` plus many submodule entry points from `bfa_modules.h`; register bit definitions come from `bfi_reg.h`; firmware mailbox/config structures come from the included BFI headers transitively.
- Integration role: this is the orchestration layer between IOC firmware bring-up, hardware interrupt plumbing, DMA queue provisioning, and higher BFA modules such as fcport, fcxp, rport, FCP, dconf, diag, flash, SFP, PHY, and FRU.
- Risks: queue and DMA setup is manual and alignment-sensitive; chip-family behavior forks in `bfa_iocfc_init_mem()` and interrupt code, so CT/CT2/CB regressions can diverge; `bfa_iocfc_cfgrsp()` only emits `IOCFC_E_CFG_DONE` when PBC/FAA-derived WWNs are populated in the visible code path, so completion depends on firmware response details; unhandled ISR classes call `WARN_ON(1)` and stop tracing.
- Study notes: read in this order: `bfa_iocfc_attach()`/`bfa_attach()`, the IOCFC FSM entry/state handlers, then `bfa_iocfc_send_cfg()` and `bfa_iocfc_cfgrsp()`, then the interrupt path (`bfa_intx`, `bfa_msix_*`, `bfa_isr_rspq/reqq`).
