# Research: sources/bpf-next/drivers/s390/cio/eadm_sch.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/eadm_sch.c`
- Purpose: CSS driver for EADM subchannels, used to submit AOB-based operations and route completions to SCM.
- Important symbols: `eadm_start_aob`, `eadm_subchannel_start/clear/irq/timeout`, `eadm_subchannel_probe/remove/shutdown`, `eadm_subchannel_driver`.
- Dependencies: `eadm_private` from `eadm_sch.h`, low-level instructions `ssch`/`csch`, CSS driver framework, ISC registration, and `scm_irq_handler()` for completion dispatch.
- Integration role: provides a pool/list of EADM subchannels, finds an idle one, starts an AOB, and handles timeout or unsolicited interrupts by scheduling evaluation.
- Risks: global `eadm_list` plus per-subchannel locking is subtle; timeout forces `clear` asynchronously; unsolicited IRQs mark state `EADM_NOT_OPER` and defer recovery through CSS todo work.
- Study notes: this is separate from CCW device FSM code; it uses subchannels directly, with its own small state machine (`EADM_IDLE/BUSY/NOT_OPER`).
