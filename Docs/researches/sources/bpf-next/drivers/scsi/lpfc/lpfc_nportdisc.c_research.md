# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_nportdisc.c

Source group: `group-003227-f018fe94f249`
Grouped report: `Docs/researches/groups/group-003227-f018fe94f249_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_nportdisc.c`
- Purpose: implements the N_Port discovery state machine for Fibre Channel login/discovery, including PLOGI, PRLI, ADISC/PDISC, LOGO/PRLO, RPI registration, recovery, and device removal.
- Important symbols/configuration: `lpfc_disc_action` is the core dispatch table indexed by `(state * event_count + event)`; `lpfc_disc_state_machine` wraps dispatch with reference management and trace logging. Key helpers include `lpfc_rcv_plogi`, `lpfc_rcv_padisc`, `lpfc_rcv_logo`, `lpfc_rcv_prli`, `lpfc_check_sparm`, `lpfc_disc_set_adisc`, and `lpfc_release_rpi`.
- Integration role: this file ties together mailbox builders/completions from `lpfc_mbox.c`, node objects (`lpfc_nodelist`), timers, FC transport role changes, NVMe target/initiator behavior, and ELS send/response helpers. It is effectively the control-plane orchestrator for remote-port lifecycle.
- Behavior highlights: it resolves PLOGI collisions, sanitizes remote service parameters before REG_LOGIN, handles pt2pt topology specially, stages deferred accept flows via mailbox completions, and updates node capabilities (`NLP_FCP_*`, `NLP_NVME_*`, `NLP_FC4_*`) from PRLI results.
- Risks: the logic is flag-dense and side-effect heavy. Correctness depends on state, timer, and reference-count interactions staying aligned across async ELS completions and mailbox callbacks. There are many mode gates: SLI3 vs SLI4, NPIV restriction, fabric vs point-to-point, FCP vs NVME, initiator vs target. Small changes can easily cause illegal transitions, leaked refs, or out-of-order responses.
- Study notes: start with `lpfc_disc_state_machine`, then read the `NLP_STE_*` rows in `lpfc_disc_action`, then trace the hot paths `rcv_plogi -> reg_login -> prli` and `mapped/unmapped -> recovery/NPR`. The mailbox/deferred-response interplay around `NLP_ACC_REGLOGIN`, RPI resume, and LOGO handling is where most subtlety lives.
