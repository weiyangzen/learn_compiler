# Research: sources/bpf-next/include/scsi/scsi_transport_srp.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_transport_srp.h`
Purpose: SRP transport class definitions for remote ports and reconnect/fail-fast/device-loss policy. Important symbols are `struct srp_rport_identifiers`, `enum srp_rport_state`, `struct srp_rport`, `struct srp_function_template`, and helpers like `srp_chkready()`. Dependencies are transport_class, mutexes, and generic SCSI timeout action types. Integration role: lets SRP initiator drivers register transport behavior, add/remove rports, and reuse common timer-driven reconnect and fast-fail policy. Risks/study notes: `srp_chkready()` maps transport state to SCSI result codes similarly to FC; timer validity and parse helpers suggest config is user-facing and must be sanitized; initiator-only vs target/initiator-shared fields are documented inside the struct.
