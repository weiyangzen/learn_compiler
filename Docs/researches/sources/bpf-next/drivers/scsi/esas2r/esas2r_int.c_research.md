# Research: sources/bpf-next/drivers/scsi/esas2r/esas2r_int.c

Source group: `group-003199-572e5438fa83`
Grouped report: `Docs/researches/groups/group-003199-572e5438fa83_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/esas2r_int.c`
- Purpose: interrupt and completion processing, deferred work scheduling, adapter/bus reset recovery, heartbeat/reset doorbell handling, and async-event parsing.
- Important symbols/configuration: `esas2r_polled_interrupt`, `esas2r_interrupt`, `esas2r_msi_interrupt`, `esas2r_adapter_interrupt`, `esas2r_get_outbound_responses`, `esas2r_do_deferred_processes`, `esas2r_process_adapter_reset`, `esas2r_do_tasklet_tasks`, `esas2r_ae_complete`, `esas2r_send_reset_ae`, `esas2r_complete_request`.
- Dependencies/integration: consumes the inbound/outbound communication lists configured by init, resolves completions through `req_table`, restarts AE requests, queues topology changes into discovery, and hands final completions back to request-specific callbacks from all other subsystems.
- Integration role: this file is the runtime dispatcher. Hardware interrupt/doorbell signals become VDA request completions, recovery actions, or async topology/control events. It is also where deferred queues are drained once reset/discovery/flash conditions allow.
- Risks: reset handling is complex and flag-driven. `esas2r_process_adapter_reset()` says it is killing active requests but iterates `defer_list`, which looks inconsistent with the comment and may indicate fragile or mistaken list handling. Completion lookup trusts the low-word handle index and exact handle match; mismatches trigger `esas2r_bugon()`. AE parsing only gives first-class treatment to RAID/LUN/disk notifications; other AE types are forwarded but not interpreted here.
- Study notes: follow two loops: outbound completions (`get_outbound_responses -> complete_request`) and deferred recovery (`do_tasklet_tasks`). `ae_complete()` is the topology event ingress, and `doorbell_interrupt()` is the firmware health/reset ingress.
