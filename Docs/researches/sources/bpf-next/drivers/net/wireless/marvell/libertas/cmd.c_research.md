# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/cmd.c

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/cmd.c`
- Purpose: command submission engine for Libertas firmware, including sync/async command queuing, power-save gating, command buffer management, and many concrete firmware commands.
- Important symbols: `lbs_cmd_copyback`, `lbs_set_ps_mode`, `lbs_allocate_cmd_buffer`, `lbs_execute_next_command`, `__lbs_cmd_async`, `__lbs_cmd`, plus helpers like `lbs_update_hw_spec`, `lbs_set_channel`, `lbs_get_rssi`, `lbs_set_11d_domain_info`, `lbs_set_reg`.
- Dependencies: `struct lbs_private` state from `dev.h`, command structures/constants from `host.h`, waitqueues/timers/spinlocks, transport callback `hw_host_to_card`.
- Integration role: central control-plane path. All higher layers ultimately serialize firmware commands through this queue/state machine.
- Risks: concurrency is nontrivial: `driver_lock`, `cur_cmd`, pending/free lists, PS state, deep sleep, event FIFO, and command timer all interact. Some failures are signaled by timeout/retry rather than explicit error (`0x0004` defer). Wrong PS handling can deadlock command flow.
- Study notes: sync commands are implemented by queuing async nodes then waiting on `cmdwait_q`; async callbacks may either copy results back or ignore them.
