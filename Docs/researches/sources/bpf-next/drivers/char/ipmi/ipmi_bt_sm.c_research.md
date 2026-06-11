# Research: sources/bpf-next/drivers/char/ipmi/ipmi_bt_sm.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_bt_sm.c`
Host-side BT state machine used under the system-interface layer (`ipmi_si.c`), implementing the BT transaction flow, stale-response draining, retries, timeout handling, and soft-reset recovery. Important symbols are `enum bt_states`, the control/status bit helpers, `bt_start_transaction()`, `bt_event()`, and `bt_detect()`, which probes capabilities with `Get BT Capabilities` to learn response timeout and retry count. Study notes: this is pure protocol logic rather than transport discovery; the module parameter `bt_debug` is the main instrumentation hook, and the reset/long-busy states are where real hardware quirks surface.
