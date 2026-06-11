# Research: sources/bpf-next/net/bluetooth/rfcomm/core.c

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/rfcomm/core.c`
Purpose: main RFCOMM protocol engine implementing sessions over L2CAP, DLC lifecycle, frame encoding/decoding, credit-based flow control, security callbacks, worker thread, and module init/exit.

Important symbols/configuration:
- Module params: `disable_cfc`, `l2cap_ertm`, `channel_mtu`.
- Global orchestration:
  - `session_list`, `rfcomm_mutex`, waitqueue `rfcomm_wq`, worker `krfcommd`.
  - `rfcomm_run()` adds a listener on RFCOMM PSM and processes sessions until stop.
- Protocol mechanics:
  - FCS helpers `__fcs`, `__fcs2`, `__check_fcs`.
  - Session/DLC management: `rfcomm_session_*`, `rfcomm_dlc_*`.
  - Frame senders: `rfcomm_send_sabm/ua/disc/dm/pn/rpn/rls/msc/test/credits/...`.
  - Receivers/parsers: `rfcomm_recv_*`, `rfcomm_process_rx`, `rfcomm_process_dlcs`, `rfcomm_process_sessions`.
- Security integration:
  - `rfcomm_check_security()` maps RFCOMM security levels to HCI auth types.
  - `rfcomm_security_cfm()` reacts to HCI encryption/auth confirmations via registered `hci_cb`.

Dependencies/integration:
- Depends on L2CAP kernel sockets (`sock_create_kern`, `kernel_bind/connect/listen/accept`), `struct rfcomm_dlc/session` definitions from `rfcomm.h`, and Bluetooth HCI callbacks.
- Socket-layer callbacks (`rfcomm_connect_ind`, `rfcomm_init_sockets`, `rfcomm_init_ttys`) connect this engine to userspace and TTY fronts.

Risks:
- Concurrency is spread across `rfcomm_mutex`, socket callbacks, per-DLC timers/refcounts, and worker-thread wakeups; lifecycle bugs would be subtle.
- `rfcomm_process_rx()` linearizes queued skbs before parsing; malformed packets are tolerated by drops, but parser correctness is critical.
- Credit-based flow control and legacy MSC flow control coexist; maintenance must preserve both modes.
- `rfcomm_kill_listener()` deletes every session in `session_list`, not just listeners, during thread shutdown; correct shutdown sequencing matters.

Study notes:
- The design is centralized: L2CAP callbacks only wake the worker, and almost all RFCOMM state transitions happen in `krfcommd`.
- DLC open is multi-stage: session connect, PN negotiation, SABM/UA, MSC exchange, then data flow.
