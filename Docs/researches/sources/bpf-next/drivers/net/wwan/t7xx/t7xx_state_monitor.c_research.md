# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_state_monitor.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_state_monitor.c`
- Purpose: FSM/state-monitor implementation for modem boot, ready, exception, stopping, and reset transitions. Owns command/event queues, notifier fanout, the FSM thread, and stage-based boot sequencing.
- Important symbols: command/event queue helpers (`t7xx_fsm_append_cmd`, `t7xx_fsm_append_event`), `fsm_routine_start()`, `fsm_routine_exception()`, `fsm_routine_stopping()`, `fsm_main_thread()`, `wait_for_expected_dev_stage`.
- Dependencies/integration: Depends on modem ops, port proxy, PCI PM, MHCCIF, CLDMA, and register-level stage reporting. Notifiers feed netdev and port subsystems.
- Risks: Boot-stage handling can requeue `FSM_CMD_START` while polling device stage, so ordering is subtle. `t7xx_fsm_broadcast_ready_state()` notifies FSM listeners before port listeners, opposite of `t7xx_fsm_broadcast_state()`, which is a behavior detail to remember when tracing readiness bugs.
- Study notes: The sequence is PRE_START -> detect stage -> possibly early fastboot config or full Linux CLDMA bring-up -> wait for both `core_md.ready` and `core_ap.ready` -> finalize PM -> READY.
