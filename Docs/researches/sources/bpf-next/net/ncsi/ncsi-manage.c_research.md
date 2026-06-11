# Research: sources/bpf-next/net/ncsi/ncsi-manage.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/ncsi-manage.c`
- Purpose: main NCSI control-plane manager implementing device registration, package/channel discovery, configuration, suspend/reset flows, monitor timers, VLAN-triggered reconfiguration, and active-channel selection.
- Important symbols: global registry (`ncsi_dev_list`, `ncsi_dev_lock`), channel/package CRUD (`ncsi_add/find/remove_*`), request lifecycle (`ncsi_alloc_request`, `ncsi_free_request`, timeout handler), work/state machines (`ncsi_probe_channel`, `ncsi_configure_channel`, `ncsi_suspend_channel`, `ncsi_dev_work`, `ncsi_process_next_channel`, `ncsi_reset_dev`), monitor (`ncsi_channel_monitor`, start/stop helpers), registration API (`ncsi_register_dev`, `ncsi_start_dev`, `ncsi_stop_dev`, `ncsi_unregister_dev`).
- Dependencies/config: broadest subsystem dependency surface; uses all NCSI packet send helpers, netdevice/VLAN APIs, workqueues, timers, OF properties for Mellanox multi-host, and `IS_ENABLED(CONFIG_NCSI_OEM_CMD_*)` branches.
- Integration role: orchestration hub for the entire NCSI subsystem; command senders and response handlers mostly mutate state so this file can drive the next transition.
- Risks: large explicit state machine with many fallthroughs and rescheduling points; failures can leave channels queued, marked dirty, invisible, or pending reset. There are also ownership/concurrency edges around request timers, monitor timers, queue/list manipulation, and RCU iteration mixed with direct frees.
- Study notes: read by state family: probe (`0x02xx`), config (`0x03xx`), suspend (`0x04xx`). The `channel_queue` is the worklist connecting discovery/policy decisions to concrete configuration or suspension actions.
