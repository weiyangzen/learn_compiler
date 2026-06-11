# Research: sources/bpf-next/drivers/platform/surface/aggregator/controller.h

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/controller.h`
- Purpose: private structural header for the SSAM controller core.
- Important types: `ssh_seq_counter`, `ssh_rqid_counter`, notifier structures (`ssam_nf_head`, `ssam_nf`), completion/event queue structures (`ssam_event_item`, `ssam_event_queue`, `ssam_cplt`), controller state enum, capability struct, and the main `struct ssam_controller`.
- Dependencies: public SSAM controller and serial-hub headers plus local `ssh_request_layer.h`; inline helpers delegate received bytes and TX wakeups into the transport layer.
- Integration role: defines the internal controller layout shared between `controller.c`, `core.c`, and other local transport files.
- Risks/study notes: state transitions are protected by an rwsem with read-side “statelock” semantics for clients; callers need to distinguish lifetime guarantees from active-state guarantees.
