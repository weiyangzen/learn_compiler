## `sources/bpf-next/net/bluetooth/mgmt_config.c`
Purpose: implements Bluetooth management operations for reading and setting default controller/system configuration TLVs, plus stub runtime-config handlers.

Important symbols/configuration:
- `HDEV_PARAM_U{8,16,32}` and `TLV_SET_*` macros build packed reply structs around `struct mgmt_tlv_hdr`.
- `read_def_system_config()` serializes many `hci_dev` defaults into a fixed packed reply; `def_le_autoconnect_timeout` is converted from jiffies to milliseconds.
- `set_def_system_config()` does a two-pass parse: first validates TLV lengths by type, then writes decoded values back into `hdev`; `def_le_autoconnect_timeout` is converted back with `msecs_to_jiffies()`.
- `read_def_runtime_config()` is currently a no-payload success stub.
- `set_def_runtime_config()` is a reject stub.

Dependencies/integration:
- Depends on kernel Bluetooth mgmt ABI types from `<net/bluetooth/mgmt.h>` and controller state in `struct hci_dev` from `<net/bluetooth/hci_core.h>`.
- Uses `mgmt_cmd_complete()` / `mgmt_cmd_status()` from `mgmt_util.c` to send mgmt replies.

Risks:
- Unsupported TLV types only emit warnings and are ignored; the command still completes successfully.
- Trailing bytes smaller than `sizeof(struct mgmt_tlv)` are silently ignored after the loop exits.
- `set_def_runtime_config()` reports status for `MGMT_OP_SET_DEF_SYSTEM_CONFIG`, not the runtime opcode; that looks like a likely bug.
- Validation is shape/type-length only; there is no semantic range checking for intervals/timeouts.

Study notes:
- The TLV type space is hardcoded twice, so read/write support must stay manually synchronized.
- The odd-looking constants like `0x00012` are still normal hex literals (`0x12`), so they are style noise rather than behavioral differences.

## `sources/bpf-next/net/bluetooth/mgmt_config.h`
Purpose: local header exposing the mgmt config command handlers.

Important symbols/configuration:
- Declares `read_def_system_config`, `set_def_system_config`, `read_def_runtime_config`, `set_def_runtime_config`.

Dependencies/integration:
- Intended for inclusion by Bluetooth mgmt dispatch code elsewhere in the subsystem.
- Relies on external definitions of `struct sock`, `struct hci_dev`, and `u16`.

Risks:
- No include guards are visible in this snippet; likely relies on include discipline or upstream conventions.
- Header only provides prototypes, so opcode-to-handler mapping is external and must remain consistent.

Study notes:
- This file is purely interface surface for `mgmt_config.c`.

## `sources/bpf-next/net/bluetooth/mgmt_util.c`
Purpose: shared management-plane utilities for building/sending mgmt events and tracking pending mgmt and mesh operations.

Important symbols/configuration:
- `create_monitor_ctrl_event()` creates monitor-channel copies of mgmt status/complete events with timestamps and cookies.
- `mgmt_alloc_skb()`, `mgmt_send_event_skb()`, `mgmt_send_event()` build/send mgmt packets with `struct mgmt_hdr`.
- `mgmt_cmd_status()` and `mgmt_cmd_complete()` queue direct replies to a requesting socket and mirror them to the monitor channel.
- Pending-command helpers: `mgmt_pending_new/add/find/foreach/remove/free/listed/valid`.
- Mesh helpers: `mgmt_mesh_foreach/next/find/add/remove`.

Dependencies/integration:
- Depends on HCI monitor transport (`hci_send_monitor_ctrl_event`, `HCI_CHANNEL_MONITOR`) and socket/channel helpers.
- Uses `hdev->mgmt_pending`, `hdev->mgmt_pending_lock`, and `hdev->mesh_pending` as integration points into `struct hci_dev`.

Risks:
- `mgmt_pending_foreach()` invokes callbacks while holding `mgmt_pending_lock`; callbacks must not recurse into code that needs the same lock.
- `mgmt_mesh_add()` copies `len` bytes into fixed `param[]`; safety depends on callers respecting `sizeof(struct mgmt_cp_mesh_send) + 31`.
- `mgmt_pending_valid()` removes from the list but does not free; caller must finish lifecycle correctly.

Study notes:
- Event sending has two audiences: requester socket and monitor socket; timestamp reuse keeps them correlated.
- The pending-command helpers are lightweight list primitives, not a full state machine.

## `sources/bpf-next/net/bluetooth/mgmt_util.h`
Purpose: declarations for mgmt utility helpers plus the concrete layouts for pending mgmt commands and pending mesh transmissions.

Important symbols/configuration:
- `struct mgmt_mesh_tx`: list node, socket owner, generated `handle`, and fixed inline parameter storage.
- `struct mgmt_pending_cmd`: opcode, `hdev`, copied params, owning socket, optional `skb`, `user_data`, and completion callback.
- Declares all send/event/pending/mesh helpers implemented in `mgmt_util.c`.

Dependencies/integration:
- Tight coupling to Bluetooth mgmt command payload structs such as `struct mgmt_cp_mesh_send`.
- Imported by mgmt feature files like `mgmt_config.c` and `msft.c`.

Risks:
- Fixed-size inline buffers in `mgmt_mesh_tx` mean ABI growth in `struct mgmt_cp_mesh_send` or caller misuse could create overflow pressure.
- Callers must obey locking/lifetime rules that are only implicit here.

Study notes:
- This header is the subsystem-private contract for mgmt helper code, not a UAPI header.

## `sources/bpf-next/net/bluetooth/msft.c`
Purpose: implements Microsoft vendor-extension support, primarily LE advertisement monitor offload, handle mapping, vendor event parsing, and suspend/resume restoration.

Important symbols/configuration:
- Vendor opcodes and packet layouts: `MSFT_OP_READ_SUPPORTED_FEATURES`, `MSFT_OP_LE_MONITOR_ADVERTISEMENT`, cancel/filter-enable ops, and `MSFT_EV_LE_MONITOR_DEVICE`.
- Runtime state:
  - `struct msft_data`: feature bitmap, vendor event prefix, monitor handle maps, address-filter list, state flags, `filter_lock`.
  - `struct msft_monitor_advertisement_handle_data`: maps controller handle to mgmt handle plus RSSI/filter parameters.
  - `struct msft_monitor_addr_filter_data`: tracks per-device address filters and add/remove state.
- Lifecycle/API:
  - `msft_register/release`, `msft_do_open/do_close`, `msft_suspend_sync/resume_sync`.
  - `msft_add_monitor_pattern`, `msft_remove_monitor`, `msft_set_filter_enable`, `msft_vendor_evt`, `msft_get_features`, `msft_curve_validity`.

Dependencies/integration:
- Uses synchronous HCI vendor commands via `__hci_cmd_sync()` / `__hci_cmd_sync_status()`.
- Integrates with generic adv monitor infrastructure (`struct adv_monitor`, `hdev->adv_monitors_idr`, monitored device notifications).
- Uses mgmt notification helpers such as `mgmt_adv_monitor_device_lost()` indirectly through monitored-device handling.

Risks:
- Locking is nontrivial: some helpers require `hdev->lock`, others `hci_req_sync_lock`, others `msft->filter_lock`; mistakes here would cause races/UAFs.
- `msft_set_filter_enable()` ignores the return code and always returns `0` after invoking the callback, so callers cannot detect transport failure from the function result.
- Address-filter state transitions (`ADDING`, `REMOVING`, etc.) are race-avoidance mechanisms; maintenance changes must preserve them carefully.
- `read_supported_features()` trusts vendor reply structure sizes after only a minimum-length check; prefix data validity depends on controller correctness.

Study notes:
- There are two monitor layers: pattern monitors exposed to mgmt and extra address-filter monitors used internally for per-device tracking when the quirk is enabled.
- Suspend/resume logic intentionally removes offloaded monitors on suspend and reconstructs them on resume/open because controller state is not persistent.

## `sources/bpf-next/net/bluetooth/msft.h`
Purpose: feature-bit definitions and build-time gated API surface for the MSFT vendor extension support.

Important symbols/configuration:
- Feature masks `MSFT_FEATURE_MASK_*` define bits returned by the vendor “supported features” command.
- Under `CONFIG_BT_MSFTEXT`, exposes monitor/query/lifecycle helpers.
- Otherwise provides stub inline implementations returning `false`, `0`, or `-EOPNOTSUPP`.

Dependencies/integration:
- Consumed by higher Bluetooth core code that wants optional MSFT support without scattered `#ifdef`s.
- Requires `struct hci_dev`, `struct adv_monitor`, `struct sk_buff`, `struct hci_request`.

Risks:
- `msft_req_add_set_filter_enable()` is declared in the enabled branch but not visible in this source subset; integration depends on its definition elsewhere.
- Stubbed behavior means callers must correctly handle `-EOPNOTSUPP` and “feature absent” semantics.

Study notes:
- This header is a classic kernel optional-feature shim: same API regardless of config, but no-op stubs when disabled.

## `sources/bpf-next/net/bluetooth/rfcomm/Kconfig`
Purpose: Kconfig entries for the RFCOMM protocol stack and its optional TTY emulation layer.

Important symbols/configuration:
- `CONFIG_BT_RFCOMM`: tristate, depends on `BT_BREDR`.
- `CONFIG_BT_RFCOMM_TTY`: bool, depends on `BT_RFCOMM` and `TTY`.

Dependencies/integration:
- Controls whether `rfcomm.o` is built at all and whether `tty.o` is linked into it.

Risks:
- TTY emulation is gated separately; code paths in `sock.c` already branch on `CONFIG_BT_RFCOMM_TTY`.

Study notes:
- This is the build-time feature switch for the entire RFCOMM subset in this manifest.

## `sources/bpf-next/net/bluetooth/rfcomm/Makefile`
Purpose: build recipe for the RFCOMM kernel object.

Important symbols/configuration:
- `obj-$(CONFIG_BT_RFCOMM) += rfcomm.o`
- `rfcomm-y := core.o sock.o`
- `rfcomm-$(CONFIG_BT_RFCOMM_TTY) += tty.o`

Dependencies/integration:
- Produces a single composite `rfcomm.o` from protocol core, socket layer, and optionally TTY glue.

Risks:
- Tight object composition means internal symbols can stay non-exported/static across these translation units only if declared appropriately in shared headers.

Study notes:
- TTY support is not a separate module; it is conditionally linked into the same RFCOMM object.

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

## `sources/bpf-next/net/bluetooth/rfcomm/tty.c`
Purpose: optional TTY emulation layer exposing RFCOMM channels as `/dev/rfcomm*` devices, plus ioctl management for creating/releasing persistent RFCOMM devices.

Important symbols/configuration:
- `struct rfcomm_dev`: tty port wrapper around an RFCOMM DLC, including addresses, channel, flags, modem status, pending RX queue, and per-device write accounting.
- Device management:
  - `rfcomm_dev_add`, `rfcomm_dev_get`, `rfcomm_create_dev`, `rfcomm_release_dev`, `rfcomm_get_dev_list/info`.
  - Sysfs attributes `address` and `channel`.
- TTY ops:
  - install/open/close/write/write_room/chars_in_buffer/flush/ioctl/throttle/unthrottle/set_termios/hangup/tiocmget/tiocmset.
- DLC callbacks retargeted from sockets to tty devices:
  - `rfcomm_dev_data_ready`, `rfcomm_dev_state_change`, `rfcomm_dev_modem_status`.

Dependencies/integration:
- Built only with `CONFIG_BT_RFCOMM_TTY`.
- Reuses existing DLCs or allocates new ones via RFCOMM core APIs.
- Integrates with Linux TTY core via `tty_port`, `tty_driver`, flip buffers, hangup/wakeup paths.

Risks:
- `RFCOMM_REUSE_DLC` moves ownership from socket to tty device and drains the socket receive queue into `dev->pending`; that handoff is lifecycle-sensitive.
- Flow control is partly a hack, as the comment notes; pending buffering and throttle behavior may be fragile under heavy traffic.
- Device lifetime spans module refs, tty-port refs, DLC refs, and sysfs device registration.

Study notes:
- This file is effectively two interfaces in one: user ioctls for device management and the tty driver implementation itself.
- `set_termios` translates POSIX settings into RFCOMM RPN control frames, but RFCOMM support is narrower than full serial semantics.

## `sources/bpf-next/net/bluetooth/sco.c`
Purpose: SCO/eSCO socket implementation for Bluetooth audio-style synchronous connections, including connection management, socket API, defer-accept handling, codec selection, and HCI callback integration.

Important symbols/configuration:
- Module param: `disable_esco`.
- `struct sco_conn`: wraps `hci_conn`, socket pointer, delayed timeout work, MTU, refcount.
- `struct sco_pinfo`: socket-private addresses, flags, voice setting, selected codec, and `sco_conn`.
- Connection flow:
  - `sco_connect()`, `sco_conn_add/del`, `sco_chan_add/del`, `sco_conn_ready()`.
  - HCI callbacks `sco_connect_cfm`, `sco_disconn_cfm`, incoming indication `sco_connect_ind`.
- Socket ops implement bind/connect/listen/accept/send/recv/shutdown/release plus Bluetooth-specific sockopts (`BT_DEFER_SETUP`, `BT_VOICE`, `BT_PKT_STATUS`, `BT_CODEC`, etc.).

Dependencies/integration:
- Uses HCI routing/connection APIs (`hci_get_route`, `hci_connect_sco`, `hci_send_sco`, callbacks).
- Hooks into generic Bluetooth socket framework and procfs/debugfs registration.
- Codec support depends on controller offload capabilities and `hdev->get_data_path_id`.

Risks:
- Refcounting between `sco_conn`, `hci_conn`, and socket is nontrivial; several helpers exist only to avoid UAF on racing disconnects/timeouts.
- Some getters/setters temporarily drop the socket lock while inspecting `hdev` codec lists; call sequencing assumes underlying objects stay valid.
- Deferred accept (`BT_CONNECT2`) is stateful and tied to first `recvmsg()`.

Study notes:
- SCO differs from RFCOMM by being packet-oriented and directly backed by HCI SCO/eSCO links rather than L2CAP.
- The code carefully supports both classic SCO and eSCO/transparent-airmode variants, with capability checks before use.

## `sources/bpf-next/net/bluetooth/selftest.c`
Purpose: Bluetooth subsystem self-test entrypoint, with visible focus here on ECDH known-answer tests and debugfs result reporting.

Important symbols/configuration:
- Built conditionally with `CONFIG_BT_SELFTEST_ECDH`.
- Embedded test vectors: `priv_*`, `pub_*`, `dhkey_*`.
- `test_ecdh_sample()` validates computed shared secrets for both sides of sample exchanges.
- `test_ecdh()` allocates `ecdh-nist-p256` KPP transform, runs 3 samples, measures runtime, stores `"PASS"`/`"FAIL"` in `test_ecdh_buffer`, and exposes it via debugfs file `selftest_ecdh`.
- `run_selftest()` sequences ECDH test then `bt_selftest_smp()`.

Dependencies/integration:
- Depends on crypto KPP API plus local helpers `set_ecdh_privkey()` and `compute_ecdh_secret()`.
- Uses debugfs and Bluetooth logging.
- Init path differs depending on whether `CONFIG_BT` is built-in or modular.

Risks:
- Failures still create the debugfs file, so consumers must read its contents rather than assuming presence means success.
- The visible tests are static known-answer tests only; they validate correctness of helper wiring, not broad crypto behavior/performance envelopes.

Study notes:
- Sample 3 uses the same private/public key on both sides, which is a useful deterministic self-check.
- Timing is reported in microseconds (`ns >> 10`), mainly for operator visibility rather than benchmarking rigor.

## `sources/bpf-next/net/bluetooth/selftest.h`
Purpose: small build-configuration wrapper controlling how Bluetooth self-tests are invoked.

Important symbols/configuration:
- When `CONFIG_BT_SELFTEST` is enabled and Bluetooth is modular, declares `bt_selftest()` for module-init use.
- Otherwise provides an inline no-op `bt_selftest()`.

Dependencies/integration:
- Lets the broader Bluetooth subsystem call `bt_selftest()` uniformly without exposing initcall details.

Risks:
- Behavior is entirely config-dependent; callers must not assume self-tests actually ran unless build settings require it.

Study notes:
- This header exists to hide the built-in vs module initialization split described in `selftest.c`.
