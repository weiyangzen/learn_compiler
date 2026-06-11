# Research: sources/bpf-next/include/net/bluetooth/rfcomm.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/bluetooth/rfcomm.h`
Purpose: public/internal definitions for Bluetooth RFCOMM, covering frame encodings, DLC/session state, socket-facing structs, tty/ioctl ABI, and core function prototypes.

Important symbols/configuration: protocol constants (`RFCOMM_SABM`, `RFCOMM_UIH`, MCC command types, V.24 modem bits, RPN settings), frame structs (`rfcomm_hdr`, `rfcomm_cmd`, `rfcomm_pn`, `rfcomm_rpn`, `rfcomm_msc`), core runtime structs (`rfcomm_session`, `rfcomm_dlc`, `rfcomm_pinfo`), refcount helpers, throttle helpers, socket options (`RFCOMM_CONNINFO`, `RFCOMM_LM_*`), and tty ioctls (`RFCOMMCREATEDEV`, etc.). `CONFIG_BT_RFCOMM_TTY` gates tty support.

Dependencies: kernel socket/bluetooth infrastructure types such as `bdaddr_t`, `struct bt_sock`, `struct socket`, `struct sk_buff`, `struct list_head`, `struct timer_list`, `mutex`, `refcount_t`, and ioctl macros.

Integration role: central contract between RFCOMM core, RFCOMM socket layer, and optional RFCOMM TTY emulation. `rfcomm_dlc` is the key per-channel state object; `rfcomm_session` owns shared transport state and DLC lists.

Risks: concurrency/lifetime management is important here. `rfcomm_dlc` mixes timers, queues, mutex, callbacks, and manual refcounting; misuse of `rfcomm_dlc_hold/put()` or throttle bits can produce leaks or use-after-free. Many bitfields/flags encode state machine progress rather than type-safe enums.

Study notes: start from `rfcomm_dlc` and its callbacks, then map outward to session ownership and socket/TTY exposure. The on-wire structs are small and packed; the larger interest is the session/DLC state model and user ABI surfaces.
