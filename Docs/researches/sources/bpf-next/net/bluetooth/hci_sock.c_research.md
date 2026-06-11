# Research: sources/bpf-next/net/bluetooth/hci_sock.c

Source group: `group-004032-99d6143a0279`
Grouped report: `Docs/researches/groups/group-004032-99d6143a0279_research.md`

## `sources/bpf-next/net/bluetooth/hci_sock.c`
Purpose: socket-facing HCI transport layer. It exposes raw/user/monitor/control/logging HCI channels to userspace, routes frames between kernel Bluetooth code and sockets, and enforces capability/channel policy.

Important symbols/configuration:
- `struct hci_pinfo` is per-socket state: bound `hdev`, HCI filter, channel, trust flags, monitor cookie, originating task name, and MTU.
- `hci_sk_list` is the global socket registry used for fanout to peers/monitors/control listeners.
- `hci_sec_filter` is the built-in raw-socket security filter limiting packet types/events/opcodes for unprivileged sockets.
- Main data paths:
  - `hci_send_to_sock()`: fanout from kernel/device to RAW and USER sockets.
  - `hci_send_to_monitor()`: mirror traffic into monitor sockets with `hci_mon_hdr`.
  - `hci_send_to_channel()` / `__hci_send_to_channel()`: generic channel broadcast.
- Control/management support:
  - `hci_mgmt_chan_register()` / `_unregister()`: pluggable management channels.
  - `hci_mgmt_cmd()`: parses management headers, validates index/permissions/lengths, and dispatches to a registered handler table.
- Socket ops of interest:
  - `hci_sock_bind()`: channel-specific bind semantics and privilege checks.
  - `hci_sock_sendmsg()`: validates channel + packet type, applies security/capability gating, and queues into `cmd_q` or `raw_q`.
  - `hci_sock_ioctl()`: legacy device/control ioctls on raw sockets.
  - `hci_sock_release()`: reverses monitor/control state, user-channel exclusivity, cookies, and device refs.

Dependencies/integration:
- Uses `hci_core.h` for device lookup, queues, controller open/close/reset, and reject-list mutation.
- Uses `hci_mon.h` for monitor protocol framing and event opcodes.
- Uses `mgmt.h` plus `mgmt_util.h` for control-channel command/event handling and version metadata.
- Interacts with generic Bluetooth socket infrastructure via `bt_sock_*`, procfs registration, SCM credentials, and network socket ops.

Integration role:
- This file is the kernel/userspace boundary for HCI control and packet I/O.
- It multiplexes multiple channel types with distinct semantics:
  - `RAW`: general HCI access with filtering/security restrictions.
  - `USER`: exclusive controller ownership for userspace stacks.
  - `MONITOR`: passive trusted telemetry stream.
  - `CONTROL` and registered mgmt channels: management command/event transport.
  - `LOGGING`: userspace-generated monitor log frames.
- It also emits monitor “control open/close/command” records so monitor tools can track socket activity, not just controller traffic.

Risks:
- Capability handling is subtle by design; trust is based on socket opener where possible, not just current caller, to avoid privilege confusion.
- Bind/rebind transitions across RAW/USER/CONTROL rely on monitor cookie/open/close sequencing; regressions would break monitor trace coherence.
- USER channel exclusivity is sensitive: it toggles `HCI_USER_CHANNEL`, removes/adds mgmt index visibility, and may directly close the device on release.
- `hci_send_to_sock()` and monitor fanout clone SKBs under lock; performance and memory pressure matter on busy controllers.
- Logging frame parsing is intentionally strict; malformed monitor logging payloads are rejected before rebroadcast.

Study notes:
- Start with `hci_sock_bind()` to understand channel modes and privilege model; most behavior differences flow from `channel`.
- Then read `hci_sock_sendmsg()` alongside `hci_send_to_sock()` to see both TX and RX routing.
- The monitor path is a separate protocol layered on top of HCI traffic; `create_monitor_event()` and `create_monitor_ctrl_*()` show the metadata model.
- Legacy raw-socket API surface still matters here: `ioctl`, `SOL_HCI` filter/cmsg options, and the built-in opcode security filter remain part of the compatibility story.
