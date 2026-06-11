# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_state_monitor.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_state_monitor.h`
- Purpose: FSM public enums, flags, and queue object definitions.
- Important symbols: FSM states/events/commands, `enum md_state`, `FSM_CMD_FLAG_*`, `struct t7xx_fsm_ctl`, `struct t7xx_fsm_event`, `struct t7xx_fsm_command`, `struct t7xx_fsm_notifier`.
- Dependencies/integration: Shared by modem ops, port control, netdev, and PCI code to post commands/events or observe modem state.
- Risks/study notes: `curr_state` and `md_state` are distinct; code uses both. `FSM_CMD_EX_REASON` is packed into `flag`, so command flags carry both control bits and an encoded exception reason.
