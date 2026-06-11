# Research: sources/bpf-next/drivers/input/misc/rave-sp-pwrbutton.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/rave-sp-pwrbutton.c`
Minimal notifier-based power-button driver for the RAVE SP MFD. `rave_sp_power_button_event()` decodes packed notifier actions with `rave_sp_action_unpack_event/value()` and reports `KEY_POWER` when `RAVE_SP_EVNT_BUTTON_PRESS` arrives. Dependencies are the RAVE SP notifier registration API and the input subsystem. Integration is event-consumer only; study note is that there is no debouncing or wakeup handling here, so those concerns must live in the MFD/firmware layer.
