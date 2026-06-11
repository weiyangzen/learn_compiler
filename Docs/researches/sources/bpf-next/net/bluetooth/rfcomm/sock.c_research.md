# Research: sources/bpf-next/net/bluetooth/rfcomm/sock.c

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/rfcomm/sock.c`
Purpose: userspace socket interface for RFCOMM, mapping `PF_BLUETOOTH/BTPROTO_RFCOMM` sockets onto RFCOMM DLCs and sessions.

Important symbols/configuration:
- Socket registry: `rfcomm_sk_list`.
- Core socket ops:
  - create/bind/connect/listen/accept/getname/sendmsg/recvmsg/shutdown/release
  - setsockopt/getsockopt for legacy `SOL_RFCOMM` and newer `SOL_BLUETOOTH` options
- DLC callbacks owned by sockets:
  - `rfcomm_sk_data_ready()` queues received data into socket receive queue and applies DLC throttle at buffer pressure.
  - `rfcomm_sk_state_change()` maps DLC state into socket state and manages accept-queue children.
- Accept path:
  - `rfcomm_connect_ind()` is called from `core.c` under RFCOMM lock to allocate child sockets for incoming channels.

Dependencies/integration:
- Relies on `rfcomm_dlc_*` APIs from `core.c`.
- Hooks into generic Bluetooth socket helpers: `bt_sock_alloc/link/unlink/wait_state/stream_recvmsg/poll/ioctl`.
- Option handling bridges RFCOMM security and defer-setup semantics into generic Bluetooth socket flags.

Risks:
- Ownership transfer between socket and DLC is delicate; destruct/close paths explicitly null `d->owner`.
- `rfcomm_connect_ind()` touches parent accept state while invoked from the protocol core; lock ordering between RFCOMM core lock and socket lock matters.
- Old and new socket option APIs coexist; behavior differences must be preserved for compatibility.

Study notes:
- Defer-setup is implemented by parking the child in `BT_CONNECT2` and completing acceptance on first receive.
- The socket layer is thin on protocol logic; most state transitions are delegated to the DLC engine.
