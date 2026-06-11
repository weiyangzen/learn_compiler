# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptlf.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptlf.c`
Purpose: runtime management of CPT logical functions. It programs LF queue thresholds, AF-side LF attributes, interrupt handlers, IRQ affinity, and LF attach/init/shutdown sequencing.

Important symbols/configuration: done interrupt coalescing constants `CPT_TIMER_HOLD`/`CPT_COUNT_HOLD`, AF register mutators `cptlf_set_pri`, `cptlf_set_eng_grps_mask`, `cptlf_set_ctx_ilen`, interrupt handlers `cptlf_misc_intr_handler` and `cptlf_done_intr_handler`, plus exported init/register/unregister helpers.

Dependencies: `otx2_cpt_common.h`, `otx2_cptlf.h`, `rvu_reg.h`, mailbox AF-reg helpers, and MMIO helpers from common code.

Integration role: this is the LF lifecycle controller shared by PF inline use and VF crypto use. It allocates/activates queues, attaches engine groups, wires interrupts, and schedules tasklet-based completion handling through `lf->wqe`.

Risks: AF register changes are per-LF mailbox round trips, so partial init failure paths matter; misc interrupt handler only acknowledges one condition due to `else if` chain; init assumes `lmt_info.base` semantics supplied elsewhere.

Study notes: read alongside `otx2_cptlf.h` for the inline queue/MMIO helpers, then alongside `otx2_cptvf_reqmgr.c` to see how done interrupts drive pending-queue draining.
