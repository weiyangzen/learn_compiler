# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_device.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_device.c`
Purpose: remote-device node state machine for ordinary discovered/login peers. It handles PLOGI/PRLI/LOGO/ADISC/FCP events, login sequencing, session registration, and shutdown.

Important symbols/configuration: major states include `__efc_d_init`, `__efc_d_wait_plogi_rsp`, `__efc_d_wait_domain_attach`, `__efc_d_wait_node_attach`, `__efc_d_port_logged_in`, `__efc_d_device_ready`, `__efc_d_device_gone`, and shutdown helpers/states. `efc_d_send_prli_rsp`, `efc_send_ls_acc_after_attach`, and `efc_process_prli_payload` are key helpers tying protocol payloads to node flags.

Dependencies/integration: consumes node/domain attach events from lower layers and invokes transport/backend hooks through `efc->tt.scsi_new_node` / `scsi_del_node`. It also uses ELS send helpers and node transition/event infrastructure.

Risks/study notes: this is heavily event-order dependent; many comments explicitly note queue-order races between WCQEs and RCQEs. Several states hold frames to serialize login/shutdown. Study the shutdown paths carefully: explicit and implicit LOGO are treated differently, and session-registration completion gates PRLI response transmission.
