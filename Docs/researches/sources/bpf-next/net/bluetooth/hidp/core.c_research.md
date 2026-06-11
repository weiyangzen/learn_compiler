# Research: sources/bpf-next/net/bluetooth/hidp/core.c

Source group: `group-004033-743e287887f6`
Grouped report: `Docs/researches/groups/group-004033-743e287887f6_research.md`

## `sources/bpf-next/net/bluetooth/hidp/core.c`
This is the core HIDP implementation: it owns session lifecycle, L2CAP binding, HID/input device registration, packet parsing, report exchange, and per-session worker-thread I/O.

- Purpose: translate a pair of connected L2CAP sockets into either a full HID device or a boot-protocol input device, then shuttle HIDP control/interrupt traffic between Bluetooth and Linux input/HID subsystems.
- Important symbols:
  - Global session management: `hidp_session_sem`, `hidp_session_list`, `hidp_session_find`, `hidp_session_new`, `hidp_session_probe`, `hidp_session_remove`, `hidp_session_unregister_conn`.
  - Runtime thread: `hidp_session_start_sync`, `hidp_session_thread`, `hidp_session_run`, `hidp_session_terminate`.
  - Device setup: `hidp_setup_hid`, `hidp_setup_input`, `hidp_session_dev_init/add/del/destroy`, async `hidp_session_dev_work`.
  - Protocol processing: `hidp_recv_ctrl_frame`, `hidp_recv_intr_frame`, `hidp_process_handshake`, `hidp_process_data`, `hidp_send_*`.
  - HID LL ops: `hidp_raw_request`, `hidp_get_raw_report`, `hidp_set_raw_report`, `hidp_output_report`.
- Dependencies/config:
  - Uses Bluetooth L2CAP sockets and `l2cap_user` registration for connection lifetime hooks.
  - Integrates with either `struct hid_device` plus `hid_ll_driver`, or legacy `struct input_dev` boot emulation.
  - User ABI depends on request structs from `hidp.h`, including report descriptor pointer/size.
- Integration role: this is the actual HIDP transport engine behind the HIDP ioctl/socket API. It sits between user-provided L2CAP sockets and the kernel HID/input stacks.
- Risks:
  - Session lifetime is intricate: refs span session list, worker thread, async device registration work, and L2CAP user callbacks.
  - Blocking waits for report return/ACK (`report_queue`) can time out or race with termination.
  - Boot fallback only understands fixed keyboard/mouse report formats; richer devices require a report descriptor and HID path.
  - Sessions are keyed by remote Bluetooth address, so multiple logical sessions per peer are intentionally rejected.
  - Several code paths assume single outstanding raw-report operations via shared wait flags.
- Study notes:
  - Read the session lifecycle in order: `hidp_connection_add` -> `hidp_session_new` -> `l2cap_register_user` -> `probe` -> thread/worker.
  - Separate control channel semantics from interrupt channel semantics.
  - Distinguish the HID path (`hid_device`) from the boot emulation path (`input_dev`); many behaviors diverge there.
