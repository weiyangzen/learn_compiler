# Research: sources/bpf-next/drivers/scsi/isci/remote_node_context.c

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/remote_node_context.c`
- Purpose: implements the `sci_remote_node_context` lifecycle/state machine that mirrors SCU remote-node context (RNC) state in software and drives post/invalidate/resume/suspend commands to hardware.
- Important symbols: `sci_remote_node_context_construct_buffer()` fills `union scu_remote_node_context`; `sci_remote_node_context_event_handler()` handles SCU RNC events; `sci_remote_node_context_suspend()/resume()/destruct()` are the public transition APIs; `sci_remote_node_context_state_table` wires entry/exit hooks for `SCI_RNC_*` states.
- Configuration/data dependencies: pulls addressing and timeout policy from `isci_host->user_parameters`, target properties from `domain_device`, port/controller linkage from `isci_remote_device`, and SCU opcodes/events from `scu_task_context.h` and `scu_event_codes.h`.
- Integration role: this is the gate between device state and request execution. `request.c` asks it to suspend on error completions and resumes it before task starts; it also posts transport setup for direct-attached devices and wakes `ihost->eventq` for observers/abort paths.
- Risks: many transitions rely on asynchronous hardware events and `destination_state` side effects; ordering is only partly guarded with `smp_wmb()` plus waitqueue wakeups. `sci_rnc_by_id()` can return `NULL`, but buffer constructors/validators assume success. Suspend/resume behavior differs for direct SATA vs expander-attached SATA, so wrong device classification would break TCi/NCQ mapping cleanup.
- Study notes: track `destination_state` carefully; it encodes deferred intent across transient states. `SCI_RNC_AWAIT_SUSPENSION` is a software wait for later hardware suspend events, while `SCI_RNC_TX_*_SUSPENDED` are hardware-confirmed states.
