# Research: sources/bpf-next/drivers/usb/chipidea/otg_fsm.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/otg_fsm.h`
- Purpose: OTG FSM timing constants and config-gated prototypes.
- Important symbols: OTG timing macros such as `TA_WAIT_VRISE`, `TA_WAIT_BCON`, `TB_SRP_FAIL`, `TB_SSEND_SRP`, plus enabled/disabled declarations for FSM helpers.
- Dependencies/integration: consumed by `otg_fsm.c` and guarded by `CONFIG_USB_OTG_FSM`.
- Risks/study notes: constants encode OTG-spec timing expectations and therefore drive behavior in the hrtimer-based FSM. Stubs return `-ENXIO`/`IRQ_NONE` when the FSM feature is disabled.
