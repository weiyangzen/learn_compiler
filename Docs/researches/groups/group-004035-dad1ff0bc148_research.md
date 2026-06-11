## `sources/bpf-next/net/bluetooth/l2cap_sock.c`
Purpose: kernel socket-layer implementation for Bluetooth L2CAP, translating generic `socket` / `sock` operations into `l2cap_chan` lifecycle, state, flow-control, and option handling. It is the main bridge between userspace socket syscalls and the internal BlueZ/L2CAP channel engine.

Important symbols/configuration: `l2cap_sock_ops` exposes the protocol ops (`bind`, `connect`, `listen`, `accept`, `sendmsg`, `recvmsg`, `setsockopt`, `getsockopt`, `shutdown`, `release`); `l2cap_chan_ops` is the callback vtable used by the L2CAP core (`new_connection`, `recv`, `ready`, `teardown`, `alloc_skb`, etc.); `l2cap_sock_init()` seeds per-socket channel defaults; `l2cap_sock_alloc()` allocates `sock` plus `l2cap_chan`; `l2cap_init_sockets()`/`l2cap_cleanup_sockets()` register the protocol family and procfs entry. Runtime feature gates visible here include `enable_ecred`, `disable_ertm`, capability checks such as `CAP_NET_BIND_SERVICE` and `CAP_NET_RAW`, and LE-vs-BR/EDR address/type validation.

Dependencies: Linux socket core (`struct socket`, `struct sock`, wait queues, skb queues, `sockptr_t` helpers), Bluetooth core helpers (`bt_sock_*`, `hci_sockcm_init`, `bt_accept_*`, `bdaddr_type_*`), HCI/L2CAP internals (`l2cap_chan_*`, `l2cap_add_psm`, `l2cap_chan_connect`, `l2cap_chan_reconfigure`, `hci_conn_get_phy`, `smp_conn_security`), and security/filter paths (`sk_filter`, `security_sk_clone`).

Integration role: inbound connections arrive through `l2cap_sock_new_connection_cb()` and are wrapped as child sockets; data path uses `l2cap_sock_sendmsg()` and `l2cap_sock_recv_cb()`/`l2cap_sock_recvmsg()`; shutdown/release coordinates socket flags, channel refs, and connection locks to close cleanly; getsockopt/setsockopt expose both legacy `SOL_L2CAP` options and newer `SOL_BLUETOOTH` controls such as `BT_SECURITY`, `BT_MODE`, `BT_PHY`, and LE MTUs.

Risks: this file is highly concurrency-sensitive, with mixed socket locks, channel locks, connection mutexes, wait queues, and explicit refcount holds (`sock_hold`, `l2cap_chan_hold_unless_zero`, `l2cap_conn_hold_unless_zero`); deferred setup and teardown paths mutate both `sk->sk_state` and `chan->state`, so ordering bugs could surface as races or wakeup mismatches; receive-buffer backpressure is subtle, especially the `rx_busy` list for ERTM/LE/ECRED where frames are already acked and cannot simply be dropped; option validity depends heavily on channel type, mode, and address family, so ABI regressions are easy if new modes/options are added.

Study notes: trace the object ownership model first (`sock` owns `l2cap_pinfo`, which points at `l2cap_chan`, while `chan->data` points back to `sock`); compare the legacy `L2CAP_OPTIONS` path against newer `BT_*` sockopts because they intentionally diverge for LE and ECRED; the mode-selection logic is worth careful review, especially `l2cap_set_mode()` and the `disable_ertm` checks, because the condition style is easy to misread and differs from other mode gates in this file.

## `sources/bpf-next/net/bluetooth/leds.c`
Purpose: integrates Bluetooth HCI device state with the kernel LED trigger subsystem, providing per-device power LEDs and a global `"bluetooth-power"` trigger.

Important symbols/configuration: `DEFINE_LED_TRIGGER(bt_power_led_trigger)` defines the global trigger; `struct hci_basic_led_trigger` wraps a `led_trigger` plus owning `hci_dev`; `hci_leds_update_powered()` updates both the per-device `hdev->power_led` and the global trigger, keeping the global LED on if any HCI device remains `HCI_UP`; `led_allocate_basic()` allocates and registers a device-managed trigger named `"<hdev->name>-power"`; `hci_leds_init()`, `bt_leds_init()`, and `bt_leds_cleanup()` are the entry points.

Dependencies: Bluetooth HCI core (`struct hci_dev`, `hci_dev_list`, `HCI_UP`, `hci_dev_list_lock`) and LED subsystem APIs (`led_trigger_event`, `led_set_brightness`, `devm_kzalloc`, `devm_kasprintf`, `devm_led_trigger_register`, `led_trigger_register_simple`).

Integration role: HCI code can call `hci_leds_update_powered()` whenever controller power state changes; device initialization attaches a per-controller trigger, while Bluetooth subsystem init/exit manages the global trigger.

Risks: global-state correctness depends on walking `hci_dev_list` under `hci_dev_list_lock`; failed device-managed allocations silently return `NULL`, so callers must tolerate missing LED support; naming and lifetime are tightly coupled to `devm_*` semantics.

Study notes: the per-device trigger is only a thin wrapper around `hci_dev` state, while the global trigger aggregates all controllers; this file is small but is a good example of subsystem-to-LED integration using device-managed resources.

## `sources/bpf-next/net/bluetooth/leds.h`
Purpose: compile-time shim for Bluetooth LED support, exposing real declarations when `CONFIG_BT_LEDS` is enabled and no-op inline stubs otherwise.

Important symbols/configuration: the single gate is `IS_ENABLED(CONFIG_BT_LEDS)`; exported APIs are `hci_leds_update_powered()`, `hci_leds_init()`, `bt_leds_init()`, and `bt_leds_cleanup()`.

Dependencies: relies on `struct hci_dev` and `bool` types being available from includers; otherwise it is purely an interface header.

Integration role: keeps call sites unconditional, so the rest of the Bluetooth stack can invoke LED hooks without local `#ifdef` clutter.

Risks: because the disabled case is silent no-op behavior, missing LED effects can be configuration-driven rather than functional bugs; includers must already have the right type definitions in scope.

Study notes: this header is purely about feature-elision and keeping the calling ABI stable across configs.

## `sources/bpf-next/net/bluetooth/lib.c`
Purpose: common Bluetooth utility/export file providing address byte-swapping, Bluetooth-status/errno translation, and standardized logging helpers.

Important symbols/configuration: `baswap()` reverses a `bdaddr_t`; `bt_to_errno()` maps Bluetooth/HCI-style status codes to Linux `errno`; `bt_status()` performs the inverse mapping for negative errnos; `bt_info()`, `bt_warn()`, `bt_err()`, plus ratelimited variants centralize logging; `bt_dbg()` and its `bt_dbg_set()` / `bt_dbg_get()` controls exist only under `CONFIG_BT_FEATURE_DEBUG`. `pr_fmt(fmt)` prefixes logs with `"Bluetooth: "`.

Dependencies: Linux export/logging infrastructure (`EXPORT_SYMBOL`, `pr_info`, `pr_warn`, `pr_err`, ratelimited variants, `va_format`), and `net/bluetooth/bluetooth.h` for Bluetooth core types.

Integration role: these helpers are generic library entry points reused across the Bluetooth stack, especially where protocol code needs stable status translation or subsystem-branded logging without duplicating mappings.

Risks: the status mappings are intentionally partial and lossy; unknown Bluetooth codes become `ENOSYS`, and unknown errnos become `0x1f`, so callers must not assume perfect round-tripping. Debug logging is runtime-gated by a static `debug_enable` flag only when the debug config is compiled in.

Study notes: `bt_to_errno()` and `bt_status()` are ABI-relevant because they shape what userspace sees from lower-level Bluetooth failures; if new controller status codes are introduced, this table must be updated explicitly.
