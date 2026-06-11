# Research: sources/bpf-next/drivers/tty/tty_buffer.c

Source group: `group-003391-4ba711d8a632`
Grouped report: `Docs/researches/groups/group-003391-4ba711d8a632_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/tty/synclink_gt.c`
Purpose: PCI TTY driver for Microgate SyncLink GT-family adapters, with dual integration paths: Linux `tty` for serial userspace and optional generic HDLC `net_device` support when `CONFIG_HDLC` is enabled. It owns adapter discovery, register programming, DMA rings, interrupt handling, modem/GPIO ioctls, and self-tests.

Important symbols/configuration:
- PCI binding: `pci_table`, `pci_driver`, `init_one()`, `remove_one()`.
- Runtime state: `struct slgt_info` holds per-port tty state, PCI/register mapping, DMA rings, timers, counters, work item, and optional `netdev`.
- Wire format/DMA: `struct slgt_desc`, descriptor access macros, fixed `DMABUFSIZE`/`DESC_LIST_SIZE`, receive/transmit ring helpers.
- Modes and programming: `async_mode()`, `sync_mode()`, `program_hw()`, `change_params()`, `set_rate()`, `tx_set_idle()`.
- Fast paths: `slgt_interrupt()`, `isr_serial()/isr_rdma()/isr_tdma()`, bottom-half `bh_handler()`, receive paths `rx_async()/rx_get_frame()/rx_get_buf()`, transmit path `tx_load()/tx_start()/isr_txeom()`.
- Userspace control: tty ops table `ops`, many `MGSL_IOC*` ioctls, `CONFIG_COMPAT` 32-bit translation, `/proc` reporting via `synclink_gt_proc_show()`.

Dependencies:
- TTY core (`tty_port`, flip buffer APIs, line discipline refs).
- PCI/MMIO/IRQ/DMA APIs.
- `linux/synclink.h` and `linux/hdlc.h` for adapter-specific ABI and optional WAN/HDLC integration.
- Timers/workqueues/spinlocks for IRQ-to-bottom-half coordination.

Integration role:
- Registers a dynamic tty driver named `ttySLG*`.
- For HDLC-capable builds, also allocates/registers `hdlc_device` instances and arbitrates exclusive use between network and tty sides via `port.count`/`netcount`.
- Programs port-local register windows via `calc_regaddr()`, while sharing adapter resources across multiport boards.

Risks:
- `remove_one()` is empty, so PCI hot-remove / per-device teardown is not implemented in this visible code.
- `register_test()` appears to invert `init_error` assignment: `info->init_error = rc ? 0 : DiagStatus_AddressFailure;` looks opposite of the surrounding test flow.
- `change_params()` accumulates `ignore_status_mask` bits without first clearing it, so repeated termios changes can leave stale ignore behavior.
- Heavy mixing of IRQ context, timers, direct `bh_handler()` calls (`rx_timeout()`), and workqueue state flags makes race analysis important.
- Uses shared MMIO base across ports with port-specific offset arithmetic; any offset mistake affects multiple channels.

Study notes:
- Read this file as three layers: lifecycle/resource management, mode programming, then IRQ/DMA data flow.
- The receive side differs sharply by mode: async uses per-character status bytes; HDLC builds frames across DMA descriptors; raw/byte-sync delivers buffers directly.
- GPIO waiting is implemented with a local linked wait structure (`cond_wait`) rather than generic kernel completion primitives.

## `sources/bpf-next/drivers/tty/sysrq.c`
Purpose: core Magic SysRq implementation. It maps SysRq keys to privileged crash/debug/recovery handlers, exposes runtime enable/disable controls, supports `/proc/sysrq-trigger`, and optionally intercepts keyboard input events to recognize Alt+SysRq and reset sequences.

Important symbols/configuration:
- Global gating: `sysrq_enabled`, `sysrq_always_enabled`, `sysrq_on()`, `sysrq_on_mask()`, `sysrq_mask()`, boot param `sysrq_always_enabled`.
- Operation table: `struct sysrq_key_op`, `sysrq_key_table[62]`, `sysrq_key_table_key2index()`, `register_sysrq_key()` / `unregister_sysrq_key()`.
- Dispatch: `__handle_sysrq()` performs RCU-protected lookup, enable-mask checks, forced console printing, and help output.
- Built-in handlers include loglevel, SAK, unraw, crash, reboot, sync, remount-ro, show locks/registers/state/memory/timers, kill/term, OOM, thaw, RT normalization, replay logs.
- Input path (`CONFIG_INPUT`): `struct sysrq_state`, `sysrq_filter()`, `sysrq_handle_keypress()`, reinjection work, reset-sequence parsing, DT config `/chosen/linux,sysrq-reset-seq`, module params `reset_seq` and `sysrq_downtime_ms`.
- Sysctl/proc integration: `sysrq_sysctl_handler()` under `kernel.sysrq`; `/proc/sysrq-trigger` write handler supports single-command or bulk mode with leading `_`.

Dependencies:
- Scheduler/debug/RCU/reboot/mm/fs subsystems because handlers trigger global actions.
- Input subsystem for live keyboard interception.
- Proc/sysctl frameworks for control surfaces.
- Workqueues/timers for deferred reset/OOM/all-CPU reporting.

Integration role:
- Central registry for in-kernel SysRq consumers.
- Serves both hardware keyboard events and explicit software triggers.
- Uses RCU + spinlock so modules can swap handlers safely while dispatch may be in flight.

Risks:
- Handlers intentionally perform disruptive operations; misuse of enable masks or proc access is high impact.
- Input-state machine is subtle: suppression, reinjection, modifier tracking, and reset-sequence cancellation must stay coherent across repeats/releases.
- `sysrq_handle_crash()` assumes an RCU read lock is held by dispatcher and explicitly unlocks before `panic()`.

Study notes:
- Separate “policy” (`sysrq_enabled`, masks, sysctl) from “mechanism” (`__handle_sysrq`, key table, input filter).
- The reset-sequence path is independent of ordinary SysRq dispatch and can reboot even when the active key combination is not producing a printable SysRq command.
- `__sysrq_swap_key_ops()` plus `synchronize_rcu()` is the key safety pattern for module-registered handlers.

## `sources/bpf-next/drivers/tty/tty.h`
Purpose: internal TTY-core header exposing non-UAPI helpers, lock-order metadata, auditing hooks, line-discipline helpers, buffer helpers, and core function prototypes shared by `drivers/tty/*`.

Important symbols/configuration:
- Logging helpers: `tty_msg`, `tty_debug`, `tty_notice`, `tty_warn`, `tty_err`, `tty_info_ratelimited`.
- Lock subclass enum: `TTY_LOCK_NORMAL`, `TTY_LOCK_SLAVE` for nested pty locking.
- Flow-state enum: `enum tty_flow_change` with `TTY_FLOW_NO_CHANGE`, `TTY_THROTTLE_SAFE`, `TTY_UNTHROTTLE_SAFE`.
- Memory-order helpers: `__tty_set_flow_change()` vs `tty_set_flow_change()`; the latter adds `smp_mb()`.
- Large set of internal prototypes for ldisc, buffering, open/release, ioctl, session handling, and write locking.
- Audit hooks compile to no-ops unless `CONFIG_AUDIT`.

Dependencies:
- Assumes full TTY core types (`tty_struct`, `tty_port`, `tty_driver`, `tty_ldisc`) and kernel locking/printk APIs.

Integration role:
- Shared contract between TTY core implementation files such as `tty_buffer.c`, `tty_audit.c`, and other internal callers.
- Encodes lock-order expectations for pty master/slave nesting and flow-control state publication.

Risks:
- This is a private header; consumers must obey the documented lock ordering and memory-barrier semantics.
- `tty_set_flow_change()`’s barrier implies paired readers elsewhere; misuse of the non-barrier form can create hard-to-see races.

Study notes:
- The most informative part is the comments on nested lock subclasses; they explain core TTY lock hierarchy better than the prototypes do.
- Audit helpers are intentionally stubbed out under `!CONFIG_AUDIT`, so callers should not depend on side effects.

## `sources/bpf-next/drivers/tty/tty_audit.c`
Purpose: per-task buffering and emission of audit records for TTY input and `TIOCSTI`, guarded by task signal-state audit flags.

Important symbols/configuration:
- Buffer object: `struct tty_audit_buf` with mutex, source `dev_t`, canonical-mode marker, fill count, and fixed `TTY_AUDIT_BUF_SIZE` data store.
- Lifecycle: `tty_audit_buf_alloc()`, `tty_audit_buf_free()`, `tty_audit_exit()`, `tty_audit_fork()`.
- Logging: `tty_audit_log()` emits `AUDIT_TTY` records containing PID/UID/loginuid/session/major/minor/comm and hex-encoded data.
- Flush path: `tty_audit_push()` checks `AUDIT_TTY_ENABLE`, locks current buffer, and pushes buffered bytes.
- Input accumulation: `tty_audit_add_data()` filters out PTY masters and optionally password-like canonical no-echo input unless `AUDIT_TTY_LOG_PASSWD` is set; it rotates buffers when device or canonicality changes or when full.
- Injection logging: `tty_audit_tiocsti()` records single-byte `TIOCSTI`.

Dependencies:
- Linux audit subsystem (`audit_log_*`, `audit_enabled`, loginuid/session helpers).
- TTY driver metadata to synthesize `dev_t`.
- Current task’s shared `signal_struct` for per-process audit state/buffer pointer.

Integration role:
- Sits on the TTY receive path as an optional side channel for security/audit observability.
- Couples process lifetime events (`fork`, `exit`) with buffered input capture.

Risks:
- State is attached to `current->signal`, so multi-threaded tasks share a single audit buffer and mutex; ordering is serialized but interleaving is possible.
- `tty_audit_exit()` swaps buffer pointer to `ERR_PTR(-ESRCH)` as a tombstone; callers must handle `ERR_PTR` carefully, which this file does.
- Logging policy intentionally skips PTY masters and hidden canonical password input in some modes; audit completeness depends on flags.

Study notes:
- The buffer pointer lifecycle (`NULL` -> allocated pointer -> `ERR_PTR(-ESRCH)`) is the core concurrency pattern here.
- `tty_audit_add_data()` is mostly about policy gating before it ever touches memory allocation.

## `sources/bpf-next/drivers/tty/tty_baudrate.c`
Purpose: library helpers for converting between termios baud encodings and concrete numeric input/output speeds, including arbitrary `BOTHER` rates and compatibility-preserving re-encoding.

Important symbols/configuration:
- Static lookup tables: `baud_table[]`, `baud_bits[]`, with sparc-specific alternate entries/order.
- Readers: `tty_termios_baud_rate()` and `tty_termios_input_baud_rate()` decode `c_cflag`/`IBSHIFT` plus `c_[io]speed`.
- Writers: `tty_termios_encode_baud_rate()` updates `c_cflag`, `c_ispeed`, `c_ospeed` to reflect actual applied rates, trying to map approximately to standard `Bxxxx` constants before falling back to `BOTHER`.
- Wrapper: `tty_encode_baud_rate()` mutates `tty->termios` directly.

Dependencies:
- Termios bit definitions (`CBAUD`, `CBAUDEX`, `BOTHER`, `IBSHIFT`) and TTY core types.

Integration role:
- Used by TTY drivers/core when reporting or normalizing speed settings, especially when hardware cannot deliver the exact requested rate.
- Exports symbols for broad in-kernel reuse.

Risks:
- Table ordering must stay synchronized with architecture termbits definitions; the file explicitly depends on that ABI contract.
- Re-encoding uses tolerance windows (`baud/50`) for legacy compatibility, so user-visible speeds may map back to neighboring standard constants rather than exact numeric values unless `BOTHER` was requested.

Study notes:
- The key distinction is decode vs encode: decode trusts existing bitfields; encode tries to preserve user intent while reflecting hardware reality.
- `B0` semantics are preserved: if output speed becomes zero, input is also forced to zero.
