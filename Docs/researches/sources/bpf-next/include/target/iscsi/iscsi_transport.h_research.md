# Research: sources/bpf-next/include/target/iscsi/iscsi_transport.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/target/iscsi/iscsi_transport.h`
- Purpose: transport abstraction layer for iSCSI fabrics. It defines the vtable that concrete transports register and the cross-file function declarations used by transport and protocol code.
- Important symbols/configuration: `struct iscsit_transport` contains hooks for NP setup/accept/free, login RX/TX, immediate/response queues, Data-Out/Data-In/status handling, PDU transmit, unmap, parameter validation, R2T tag assignment, and supported protection ops. `iscsit_priv_cmd()` exposes transport-private tail storage placed after `struct iscsit_cmd`.
- Dependencies/integration: directly includes `iscsi_target_core.h`, so transports operate on `iscsit_cmd`, `iscsit_conn`, `iscsi_np`, `iscsi_login`, and `iscsi_r2t`. It also binds to generic target-core protection via `enum target_prot_op`.
- Integration role: exported functions show module boundaries: transport registration in `iscsi_target_transport.c`, protocol/command handling in `iscsi_target.c`, ERL0/ERL1 helpers, utility allocation/release helpers, negotiation, login, and parameter parsing.
- Risks/study notes: transport drivers must implement a broad contract correctly; ownership and completion semantics are spread across queue, xmit, and free hooks. `priv_size` plus `iscsit_priv_cmd()` means ABI/layout assumptions matter when allocating command objects.
