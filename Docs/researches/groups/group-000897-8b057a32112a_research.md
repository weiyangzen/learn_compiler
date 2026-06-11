## `sources/bpf-next/arch/um/Kconfig`
Purpose: top-level UML architecture configuration. It defines the base `UML`/`MMU` arch symbols, wiring to generic kernel capabilities, memory/linking behavior, optional host integration like `HOSTFS`/`MCONSOLE`, and UML-only features such as time-travel mode.

Important symbols/configuration: `UML` selects many generic arch capabilities; `SMP` is gated by `UML_SUBARCH_SUPPORTS_SMP`; `STATIC_LINK` toggles static vs shared linking and drives `LD_SCRIPT_*`; `UML_TIME_TRAVEL_SUPPORT` and `UML_MAX_USERSPACE_ITERATIONS` control deterministic/test execution mode; `KERNEL_STACK_ORDER`, `PGTABLE_LEVELS`, and `KASAN_SHADOW_OFFSET` tune runtime layout.

Dependencies/integration: includes `arch/$(HEADER_ARCH)/um/Kconfig`, then `arch/um/drivers/Kconfig`, then power-management Kconfig. Driver build behavior in later Makefiles depends on many of these symbols (`HOSTFS`, `MCONSOLE`, `UML_RTC`, `UML_PCI*`, `UML_DMA_EMULATION`, etc.).

Risks/study notes: several options encode non-obvious host/runtime constraints, especially `STATIC_LINK` vs NSS/networking and `UML_TIME_TRAVEL_SUPPORT` vs `SMP`/benchmarking. The `ARCH_HAS_GCOV_PROFILE_ALL` select contains a compiler-version workaround that is easy to overlook when debugging missing coverage support.

## `sources/bpf-next/arch/um/Kconfig.debug`
Purpose: UML-specific debug/profiling toggles.

Important symbols/configuration: `GPROF` requires `DEBUG_INFO` and `FRAME_POINTER`; `GCOV` requires `DEBUG_INFO` and forbids `KCOV`/`MODULES`; `EARLY_PRINTK` defaults on and writes logs directly to stdout.

Dependencies/integration: these symbols affect instrumentation in the UML kernel build and interact with the main Kconfig selects in `arch/um/Kconfig`.

Risks/study notes: `GCOV` and `KCOV` are mutually exclusive here, and `GCOV` is disabled for modular builds. `EARLY_PRINTK` being default-on changes very early boot visibility and can affect debugging expectations.

## `sources/bpf-next/arch/um/Makefile`
Purpose: UML arch build glue. It selects defconfigs, sets include paths and compile/link flags, pulls in host/subarch make fragments, and exports link-script inputs for UML-specific `vmlinux` linking.

Important symbols/configuration: `KBUILD_DEFCONFIG` depends on `SUBARCH`/host `uname -m`; `HEADER_ARCH` normalizes x86 variants; `KBUILD_CFLAGS` injects symbol remaps like `-Derrno=kernel_errno`, `-Dstrrchr=kernel_strrchr`, `-Dlongjmp=kernel_longjmp`; `USER_CFLAGS` strips kernel-only defines for host-side helper code; `CFLAGS_vmlinux` exports UML link flags and wrappers.

Dependencies/integration: includes `arch/um/Makefile-skas`, `arch/$(HEADER_ARCH)/Makefile.um`, and `arch/um/Makefile-os-Linux`. Driver/helper code relies on these remapped symbols and mixed host/kernel compilation modes.

Risks/study notes: the symbol remapping is ABI-relevant for host-libc coexistence; missing it can produce link collisions or macro breakage. `SHELL := bash` is a hard requirement for some build steps. Static vs dynamic link flags are selected indirectly by Kconfig, not here.

## `sources/bpf-next/arch/um/drivers/Kconfig`
Purpose: Kconfig for UML character, network, PCI, and RTC drivers.

Important symbols/configuration: console/channel backends (`SSL`, `NULL_CHAN`, `PORT_CHAN`, `PTY_CHAN`, `TTY_CHAN`, `XTERM_CHAN`), default channel strings (`CON_ZERO_CHAN`, `CON_CHAN`, `SSL_CHAN`), `UML_NET_VECTOR`, `VIRTIO_UML`, `UML_RTC`, `UML_PCI*`, and `UML_SOUND`.

Dependencies/integration: many channel backends feed the generic line/channel code. `UML_NET_VECTOR` enables the vector networking stack. `UML_PCI` selects emulation prerequisites like `UML_IOMEM_EMULATION` and `UML_DMA_EMULATION`.

Risks/study notes: `NOCONFIG_CHAN` auto-enables fallback behavior if any channel types are disabled; that directly affects runtime parsing in `chan_kern.c`. `UML_PCI_OVER_VIRTIO_DEVICE_ID` defaults to invalid `-1`, so the feature can compile yet fail at probe.

## `sources/bpf-next/arch/um/drivers/Makefile`
Purpose: kbuild manifest for UML drivers and mixed kernel/user object aggregation.

Important symbols/configuration: composite objects like `vector-objs`, `mconsole-objs`, `ubd-objs`, `rtc-objs`, `vfio_uml-objs`; `obj-$(CONFIG_...)` conditionally includes devices; `USER_OBJS` marks host-side objects; `CFLAGS_null.o` injects `DEV_NULL`; `CFLAGS_xterm.o` bakes the configured emulator string.

Dependencies/integration: includes `arch/um/scripts/Makefile.rules`, which likely handles the mixed host/kernel build model. Channel, block, RTC, networking, and watchdog drivers are all registered here.

Risks/study notes: UML relies on split kernel/user objects for several devices, so wrong object grouping breaks runtime helper behavior. The comment about `pcap` shows a known kbuild limitation and hints at dead/disabled linkage paths.

## `sources/bpf-next/arch/um/drivers/chan.h`
Purpose: shared interface for UML channel objects used by console/TTY backends.

Important symbols/configuration: `struct chan` stores backend ops, direction flags, `fd_in`/`fd_out`, primary/backend state, and membership in active/free lists. Declares parsing, I/O, activation, close, SIGWINCH, window-size, and config-string helpers.

Dependencies/integration: depends on `chan_user.h` for `chan_ops` and on `line.h` for line ownership. `line.c`, `ssl.c`, and `stdio_console.c` use these APIs.

Risks/study notes: the split between `fd_in` and `fd_out` matters in time-travel blocking-output mode. `primary` drives error propagation and control-path behavior across many call sites.

## `sources/bpf-next/arch/um/drivers/chan_kern.c`
Purpose: kernel-side channel lifecycle and dispatch layer. It parses configured backend strings, opens/closes channels, manages read/write IRQs, handles window-size and config serialization, and bridges input into TTY flip buffers.

Important symbols/configuration: `need_output_blocking()` switches behavior for time-travel modes; `open_one_chan()` duplicates/blocking-configures `fd_out` when needed; `free_irqs()` and `close_one_chan()` defer IRQ teardown safely; `chan_table[]` maps backend names to `chan_ops`; `parse_chan_pair()` supports `in,out` or single shared endpoints; `chan_interrupt()` performs byte-at-a-time read into the TTY layer.

Dependencies/integration: uses `line_setup_irq`, `um_free_irq`, `register_winch`, `os_*` fd helpers, and per-backend ops from user-side channel files. `CONFIG_NOCONFIG_CHAN` provides stub ops for compiled-out backends.

Risks/study notes: `parse_chan_pair()` mutates the input string in place by writing `'\0'`; callers must pass owned/mutable storage. Secondary-channel parse failure after a successful first parse can leak partially constructed state until the next reset. Input processing is bytewise and reschedules delayed work if TTY buffer room is unavailable, so throughput is intentionally simple rather than high-performance.

## `sources/bpf-next/arch/um/drivers/chan_user.c`
Purpose: host-side generic channel helpers plus SIGWINCH relay support.

Important symbols/configuration: `generic_read`/`generic_write` normalize host syscalls to UML error conventions; `generic_console_write()` temporarily relaxes tty output mode so `\n` behaves correctly; `register_winch()` and the `winch_thread()`/`winch_tramp()` path create a helper thread that converts host `SIGWINCH` events into a file-descriptor-driven notification channel.

Dependencies/integration: used by most channel backends (`fd`, `null`, `port`, `pty`, `tty`). Depends on `os_*`, `run_helper_thread`, and winch IRQ registration supplied elsewhere.

Risks/study notes: `generic_write()` only retries short writes after signal interruption; nonblocking short-write handling relies on caller behavior. The SIGWINCH bridge uses helper-thread/session control and pipe synchronization, so failures there silently degrade resize support rather than basic I/O.

## `sources/bpf-next/arch/um/drivers/chan_user.h`
Purpose: public host-side channel API.

Important symbols/configuration: `struct chan_opts` carries announce callback, xterm title, and raw-mode preference; `struct chan_ops` defines backend hooks for init/open/read/write/window-size/free/winch. Exports standard backends (`fd_ops`, `null_ops`, `port_ops`, `pts_ops`, `pty_ops`, `tty_ops`, `xterm_ops`) plus generic helper functions and the `__channel_help` macro.

Dependencies/integration: included by channel backends and by `chan.h`/`line.h`.

Risks/study notes: `chan_ops->init` receives the backend-specific suffix after the type key; parsing contracts are backend-owned. `winch` is just a capability flag; actual SIGWINCH wiring happens in higher layers.

## `sources/bpf-next/arch/um/drivers/cow.h`
Purpose: public API for UML COW disk header parsing/writing and layout calculations.

Important symbols/configuration: `init_cow_file`, `read_cow_header`, `write_cow_header`, `cow_sizes`, and a generic `file_reader` callback shape.

Dependencies/integration: consumed by `ubd_kern.c` and implemented in `cow_user.c`.

Risks/study notes: the API exposes versioned header parsing and offset outputs separately, which is necessary because older formats differ in bitmap/data alignment rules.

## `sources/bpf-next/arch/um/drivers/cow_sys.h`
Purpose: thin compatibility layer mapping generic COW helper expectations onto UML memory/file primitives.

Important symbols/configuration: `cow_malloc`, `cow_free`, `cow_printf`, `cow_strdup`, `cow_seek_file`, `cow_file_size`, `cow_write_file`.

Dependencies/integration: included only by `cow_user.c`; delegates to `uml_kmalloc`, `kfree`, and `os_*`.

Risks/study notes: this is effectively a portability shim; any semantic mismatch in `os_*` return conventions propagates directly into COW handling.

## `sources/bpf-next/arch/um/drivers/cow_user.c`
Purpose: COW file format implementation for UML block devices. It defines header layouts for versions 1/2/3, computes bitmap/data offsets, writes new headers, reads old/broken headers, and initializes sparse COW files.

Important symbols/configuration: `struct cow_header_v1/v2/v3/v3_broken`; `COW_MAGIC`, `COW_VERSION`; `cow_sizes()`; `absolutize()` for storing absolute backing paths; `read_cow_header()` detects native/big-endian and the historic broken 64-bit V3 layout; `init_cow_file()` writes the header and extends the file to the data end.

Dependencies/integration: called by `ubd_kern.c`; uses the `kernel_strrchr` name directly because arch Makefile remaps `strrchr`.

Risks/study notes: path handling mutates the input string temporarily and uses `chdir`, so this code assumes controlled helper-thread context. V3 broken-layout recovery is intentionally bug-compatible; that is crucial when handling historical images. Alignment zero is detected but only logged, not always turned into a hard failure.

## `sources/bpf-next/arch/um/drivers/fd.c`
Purpose: `fd:` channel backend that binds a UML line/console directly to an existing host file descriptor.

Important symbols/configuration: `struct fd_chan` stores fd number, raw-mode flag, saved termios, and printable name; `fd_init()` parses `:N`; `fd_open()` optionally switches the tty to raw mode; `fd_close()` restores termios; `fd_ops` advertises window-size and winch support.

Dependencies/integration: plugged into `chan_table[]` in `chan_kern.c` and uses generic channel helpers.

Risks/study notes: `fd_open()` returns the original fd rather than duplicating it, so ownership/lifetime assumptions matter. Raw-mode restoration is best-effort and only applied to tty fds.

## `sources/bpf-next/arch/um/drivers/harddog.h`
Purpose: host helper interface for the UML watchdog driver.

Important symbols/configuration: `start_watchdog`, `stop_watchdog`, `ping_watchdog`.

Dependencies/integration: implemented in `harddog_user.c`, called by `harddog_kern.c`, optionally exported by `harddog_user_exp.c`.

Risks/study notes: the API is intentionally minimal; all policy is in the kernel-side miscdevice layer.

## `sources/bpf-next/arch/um/drivers/harddog_kern.c`
Purpose: kernel-side `/dev/watchdog` miscdevice for UML, delegating real timeout enforcement to a host helper process.

Important symbols/configuration: singleton state via `timer_alive`, `harddog_in_fd`, `harddog_out_fd`; `harddog_open()` enforces one opener and starts the helper; `harddog_write()` and `WDIOC_KEEPALIVE` call `ping_watchdog`; `harddog_ioctl()` exposes only a small watchdog ioctl subset.

Dependencies/integration: optionally asks `mconsole_notify_socket()` for a socket to pass to the helper, and uses `start_watchdog`/`stop_watchdog`/`ping_watchdog` from host-side code.

Risks/study notes: no timeout-setting or disable-magic semantics beyond open/close are implemented. `WDIOC_SETTIMEOUT` is advertised in `ident.options` but there is no handler, which is a potential interface inconsistency.

## `sources/bpf-next/arch/um/drivers/harddog_user.c`
Purpose: spawns and manages the host `uml_watchdog` helper.

Important symbols/configuration: `pre_exec()` wires helper stdio to pipes; `start_watchdog()` chooses `-mconsole <sock>` or `-pid <pid>` invocation, spawns `/usr/bin/uml_watchdog`, and waits for a one-byte readiness signal; `ping_watchdog()` writes newline keepalives.

Dependencies/integration: used only by `harddog_kern.c`; relies on `run_helper`, `helper_wait`, and `os_pipe`.

Risks/study notes: helper path is hard-coded to `/usr/bin/uml_watchdog`. The comment notes `os_getpid()` is not SMP-correct. Readiness signaling is fragile if the helper protocol changes.

## `sources/bpf-next/arch/um/drivers/harddog_user_exp.c`
Purpose: conditional symbol export wrapper for watchdog host-helper functions.

Important symbols/configuration: `EXPORT_SYMBOL(start_watchdog/stop_watchdog/ping_watchdog)` only when `CONFIG_UML_WATCHDOG` is modular.

Dependencies/integration: supports module linkage when the watchdog driver is built as a module.

Risks/study notes: none beyond standard export visibility; it exists purely for modular builds.

## `sources/bpf-next/arch/um/drivers/hostaudio_kern.c`
Purpose: host audio relay exposing `/dev/dsp` and `/dev/mixer` inside UML by proxying to host OSS devices.

Important symbols/configuration: module params/boot args `dsp` and `mixer`; `hostaudio_*` file ops proxy reads/writes/ioctls to host fds; `hostmixer_*` does mixer ioctl/open/release; module init registers sound DSP and mixer devices.

Dependencies/integration: depends on old OSS sound interfaces and `os_open_file`/`os_ioctl_generic`/`os_read_file`/`os_write_file`.

Risks/study notes: `hostmixer_open_mixdev()` logs `dsp` rather than `mixer` on failure, which looks like a bug. In the same function, `state->fd` is never assigned before `file->private_data = state`, so `hostmixer_release()` would close an uninitialized fd. This file deserves close review if audio matters.

## `sources/bpf-next/arch/um/drivers/line.c`
Purpose: generic TTY line layer shared by UML consoles and serial lines. It provides ring-buffered output, IRQ hookup, TTY port lifecycle, runtime reconfiguration, SIGWINCH management, and mconsole device registration hooks.

Important symbols/configuration: fixed `LINE_BUFSIZE` ring buffer with `buffer_data()`/`flush_buffer()`; `line_write()` tries direct channel write first, then buffers residue; `line_setup_irq()` installs read/write IRQs; `setup_one_line()` parses runtime config and registers/unregisters TTY devices; `register_lines()` allocates the tty driver and initializes each `struct line`; the lower half of the file tracks active winch handlers and propagates `SIGWINCH` to pgrps.

Dependencies/integration: tightly coupled with `chan_kern.c`, `chan_user.c`, TTY core, `mconsole_kern.c`, and host IRQ wrappers.

Risks/study notes: `line_destruct()` assumes `tty_port_tty_get()` returns a valid tty and immediately dereferences it; the code does not null-check before `tty->driver_data`. Output buffering is simple, single-buffer, and protected by spinlocks, which is fine for console/serial workloads but not optimized for high bandwidth. Runtime reconfiguration unregisters devices before reparsing, so error paths must rebuild cleanly.

## `sources/bpf-next/arch/um/drivers/line.h`
Purpose: declarations and core data structures for the generic UML line layer.

Important symbols/configuration: `struct line_driver` carries tty driver metadata plus mconsole hooks; `struct line` stores tty port state, channel list, buffer pointers, IRQ numbers, throttling flag, delayed work, and driver backpointer.

Dependencies/integration: shared by `line.c`, `chan.h`, `ssl.c`, and `stdio_console.c`.

Risks/study notes: the ring buffer fields are intentionally low-level (`buffer`, `head`, `tail`) rather than a kfifo abstraction; comments note this as a technical debt area.

## `sources/bpf-next/arch/um/drivers/mconsole.h`
Purpose: wire protocol and handler interface for UML’s management console.

Important symbols/configuration: packet structs `mconsole_request`, `mconsole_reply`, `mconsole_notify`; `MCONSOLE_MAGIC`, `MCONSOLE_MAX_DATA`, `MCONSOLE_VERSION`; command registration types `mconsole_command`, `mc_request`, and `enum mc_context`.

Dependencies/integration: shared between `mconsole_kern.c` and `mconsole_user.c`, and referenced by drivers that expose mconsole devices.

Risks/study notes: payload size is fixed at 512 bytes per packet, so replies must chunk. Protocol versioning is explicit and older version-0 clients are rejected in user code.

## `sources/bpf-next/arch/um/drivers/mconsole_kern.c`
Purpose: kernel-side management console implementation. It handles the UNIX socket IRQ, command dispatch, `/proc` query forwarding, device hotplug/config/remove hooks, stop/go control, panic/boot notifications, and console streaming back to mconsole clients.

Important symbols/configuration: `mconsole_interrupt()` routes interrupt-context or deferred-process-context commands; `mconsole_stop()` blocks UML until a `go` arrives; `mconsole_register_dev()` and `mconsole_find_dev()` back dynamic device config APIs; the `mem` pseudo-device supports memory hotplug/unplug; `with_console()` temporarily registers a client for streamed console output; init paths mount proc, create the socket, optionally notify external listeners, and register panic notifiers.

Dependencies/integration: uses `mconsole_user.c` for packet parsing/reply/send logic, `line`/`ubd`/`vector` devices for config/remove hooks, `os_create_unix_socket`, and Linux proc/fs/console infrastructure.

Risks/study notes: `mc_requests` is manipulated with local IRQ masking rather than a dedicated lock, relying on UML’s execution model. `mconsole_stop()` performs a blocking command loop on the socket fd and special-cases `sysrq`; that path is subtle and stateful. Memory hotplug bookkeeping (`unplugged_pages`, `unplug_index`) is custom and worth careful review if modified.

## `sources/bpf-next/arch/um/drivers/mconsole_kern.h`
Purpose: kernel-private mconsole declarations and helper macro.

Important symbols/configuration: `struct mconsole_entry`, `struct mc_device`, and `CONFIG_CHUNK` for incremental config-string assembly. `mconsole_register_dev()` is a no-op stub when `CONFIG_MCONSOLE` is off.

Dependencies/integration: included by line, block, and network drivers that expose mconsole-managed devices.

Risks/study notes: `CONFIG_CHUNK` counts the trailing terminator separately via the `end` argument, so callers need to follow its idiom exactly to size buffers correctly.

## `sources/bpf-next/arch/um/drivers/mconsole_user.c`
Purpose: socket/protocol-side mconsole support shared into UML user-space context.

Important symbols/configuration: static `commands[]` table maps command strings to handlers and execution context; `mconsole_get_request()` receives and validates a packet, handles legacy version-0 clients, and parses the command; `mconsole_reply_len()` chunks replies; `mconsole_notify()` sends async notify packets over a lazily created datagram socket.

Dependencies/integration: called from the kernel-side IRQ handler and notification paths.

Risks/study notes: `mconsole_get_request()` replies on version mismatch but does not immediately return, so the rest of the command path still runs. That looks suspicious and could lead to double replies or unexpected handling. `notify_sock` creation is only loosely synchronized via `lock_notify()`/`unlock_notify()` around initialization, not around sends.

## `sources/bpf-next/arch/um/drivers/null.c`
Purpose: `null:` channel backend that discards output and never produces input.

Important symbols/configuration: `null_open()` opens `DEV_NULL`; `null_read()` returns `-ENODEV`; `null_ops` reuses generic write/console/window helpers.

Dependencies/integration: selected via channel parsing and compiled with `DEV_NULL` from the driver Makefile.

Risks/study notes: output still goes through `generic_write`, so behavior is whatever the host null device provides. `dev_out` is left `NULL`, which affects config-string reconstruction.

## `sources/bpf-next/arch/um/drivers/port.h`
Purpose: kernel/user interface for telnet-style port channel support.

Important symbols/configuration: APIs for per-port state, waiting for connections, accepting/listening, cleanup, and fd receipt.

Dependencies/integration: implemented across `port_kern.c` and `port_user.c`; used by the `port:` channel backend.

Risks/study notes: the split API mirrors UML’s mixed kernel/user execution model, so call context matters.

## `sources/bpf-next/arch/um/drivers/port_kern.c`
Purpose: kernel-side connection broker for `port:` channels. It listens on TCP ports, spawns telnet helpers, queues accepted connections, and hands them to waiting UML lines.

Important symbols/configuration: `struct port_list`, `port_dev`, `connection`; `port_interrupt()` schedules accept work; `port_accept()` calls `port_connection()`, installs an IRQ on the helper pipe, and either queues the connection or sends the `NO_WAITER_MSG`; `port_wait()` blocks until a completed connection is available.

Dependencies/integration: uses `um_request_irq`, `os_rcv_fd_msg`, `port_user.c` accept/listen helpers, and is wrapped by the `port` channel backend.

Risks/study notes: `pipe_interrupt()` moves a connection to `connections` list without taking `port->lock`, but `port_wait()` removes from that list under the lock; list synchronization deserves scrutiny. The accept side uses workqueue + IRQ + completion indirection, so teardown order matters.

## `sources/bpf-next/arch/um/drivers/port_user.c`
Purpose: host-side implementation of `port:` channels and the telnet helper launch path.

Important symbols/configuration: `port_init()` parses `:PORT`, acquires kernel-side per-port state, and stores raw-mode preference; `port_open()` waits for an incoming connection and optionally switches it to raw mode; `port_listen_fd()` creates a nonblocking TCP listener; `port_connection()` accepts a connection and spawns `in.telnetd -L <port-helper>` with a socketpair/pipe for fd passing.

Dependencies/integration: paired with `port_kern.c`; depends on `UML_PORT_HELPER` env override and `OS_LIB_PATH "/uml/port-helper"` default.

Risks/study notes: the runtime depends on external helper binaries being installed and executable. `port_close()` does not restore saved termios when raw mode was enabled, unlike `fd_close()`.

## `sources/bpf-next/arch/um/drivers/pty.c`
Purpose: `pty:` and `pts:` channel backends for host pseudo-terminals.

Important symbols/configuration: `pty_chan_init()` stores announce callback/device/raw state; `pts_open()` uses `get_pty()` and `ptsname()`; `pty_open()` scans legacy `/dev/pty[pqrs][0-f]` masters via `getmaster()`; both announce assigned devices when requested.

Dependencies/integration: registered as `pty_ops` and `pts_ops` in `chan_kern.c`.

Risks/study notes: the legacy PTY scan exists for older systems and is host-environment-sensitive. `ptsname(fd)` result is copied into owned storage, which avoids later libc pointer lifetime issues.

## `sources/bpf-next/arch/um/drivers/random.c`
Purpose: host `/dev/random` bridge exposed as a hardware RNG driver inside UML.

Important symbols/configuration: `rng_dev_read()` blocks by waiting on a SIGIO-backed completion when `os_read_file` returns `-EAGAIN`; `random_interrupt()` completes waiters; init opens `/dev/random`, installs an IRQ, marks SIGIO as broken, and registers `struct hwrng`.

Dependencies/integration: uses `um_request_irq`, `add_sigio_fd`, `ignore_sigio_fd`, `deactivate_fd`, and hwrng core APIs.

Risks/study notes: there are two cleanup paths: module exit and `__uml_exitcall(cleanup)`, and both close `random_fd`; the intended lifecycle is subtle. The driver assumes host `/dev/random` supports the expected nonblocking/SIGIO behavior.

## `sources/bpf-next/arch/um/drivers/rtc.h`
Purpose: public interface for UML RTC helper operations.

Important symbols/configuration: start/stop, enable/disable alarm, and time-travel alarm injection.

Dependencies/integration: implemented in `rtc_user.c`, consumed by `rtc_kern.c`.

Risks/study notes: interface explicitly carries a `timetravel` boolean, reflecting two distinct backend implementations.

## `sources/bpf-next/arch/um/drivers/rtc_kern.c`
Purpose: UML RTC platform driver integrating wake alarms with both normal execution and time-travel mode.

Important symbols/configuration: `uml_rtc_read_time()` uses `read_persistent_clock64`; `uml_rtc_alarm_irq_enable()` maps RTC alarms to timerfd or time-travel events; `uml_rtc_interrupt()` clears alarm state, wakes the system, and emits `RTC_IRQF | RTC_AF`; probe allocates/registers the RTC and enables wakeup.

Dependencies/integration: depends on `rtc_user.c` helpers, platform bus, power-management wake APIs, and optional `CONFIG_UML_TIME_TRAVEL_SUPPORT`.

Risks/study notes: alarm enable logic computes `secs = uml_rtc_alarm_time - ts.tv_sec` in unsigned arithmetic; past alarms could underflow into a huge delay if not guarded elsewhere. Device registration is split into driver registration plus manual platform-device allocation.

## `sources/bpf-next/arch/um/drivers/rtc_user.c`
Purpose: host-side RTC alarm backend.

Important symbols/configuration: in time-travel mode it uses a pipe and manual alarm writes (`uml_rtc_send_timetravel_alarm()`); otherwise it uses `timerfd_create()` plus SIGIO workaround registration. `uml_rtc_enable_alarm()` programs timerfd expiration and `uml_rtc_stop()` tears down the correct resources.

Dependencies/integration: called only from `rtc_kern.c`; uses `sigio_broken`, `add_sigio_fd`, and `ignore_sigio_fd`.

Risks/study notes: timerfd mode depends on SIGIO shims because plain timerfd readiness is not enough for UML’s IRQ model. Stop-path behavior differs by mode and must match start-path exactly.

## `sources/bpf-next/arch/um/drivers/ssl.c`
Purpose: UML serial-line driver built on the generic line/channel layer.

Important symbols/configuration: `NR_PORTS = 64`; `opts` sets announce callback, xterm title template, and raw mode; `driver` defines tty metadata and mconsole hooks under device name `ssl`; `ssl_init()` registers tty lines, optionally prefixes xterm titles with UMID, configures each line from command-line/default Kconfig strings, and registers a console.

Dependencies/integration: uses `line.c` extensively, is configurable via `ssl`/`ssl-non-raw` boot options, and exposes mconsole config/remove support.

Risks/study notes: default config comes from `CONFIG_SSL_CHAN`; invalid per-line config only logs and leaves the rest of init proceeding. Console writes bypass buffering and call `console_write_chan()` directly under the line spinlock.

## `sources/bpf-next/arch/um/drivers/stderr_console.c`
Purpose: minimal console that writes kernel output straight to host stderr.

Important symbols/configuration: `use_stderr_console` is controlled by `stderr=` boot arg; `stderr_console_write()` writes to fd 2 through `generic_write`; it registers very early with `console_initcall`, then deliberately unregisters later with `__initcall(unregister_stderr)`.

Dependencies/integration: independent fallback console.

Risks/study notes: the explicit late unregister exists because staying registered breaks `/dev/console` opening later. This console is for early visibility, not a persistent runtime console.

## `sources/bpf-next/arch/um/drivers/stdio_console.c`
Purpose: UML virtual console driver for `tty*` consoles, using the generic line/channel infrastructure.

Important symbols/configuration: `MAX_TTYS = 16`; `opts` sets console announce/title/raw defaults; `driver` registers mconsole device name `con`; `stdio_init()` registers all lines, resolves default configs from `vt_conf`, `def_conf`, `CONFIG_CON_CHAN`, and `CONFIG_CON_ZERO_CHAN`, then registers the console.

Dependencies/integration: mirrors `ssl.c` but for system consoles rather than serial lines. Boot option `con...` is parsed by `console_chan_setup()` with a special case to ignore `console=`.

Risks/study notes: the `"sole="` check is intentionally a suffix test for `console=` because `__setup("con", ...)` matches both. Default console 0 and other consoles can differ because of separate Kconfig defaults.

## `sources/bpf-next/arch/um/drivers/stdio_console.h`
Purpose: tiny header for stdio console support.

Important symbols/configuration: declares `save_console_flags()` only.

Dependencies/integration: visible here, but the implementation is not in the provided subset.

Risks/study notes: since the implementation is absent, this header is only a weak integration clue.

## `sources/bpf-next/arch/um/drivers/tty.c`
Purpose: `tty:` channel backend that opens a named host tty device path.

Important symbols/configuration: `tty_chan_init()` parses `:PATH`; `tty_open()` chooses `O_RDONLY`/`O_WRONLY`/`O_RDWR` based on input/output flags and optionally switches raw mode; `tty_ops` reuses generic close/read/write/window helpers.

Dependencies/integration: available through `chan_kern.c` backend parsing.

Risks/study notes: unlike `fd`/`port`, close is just `generic_close`, so raw-mode restoration is not done here. That may be intentional or a behavioral inconsistency.

## `sources/bpf-next/arch/um/drivers/ubd.h`
Purpose: shared declarations for UML block-device helper thread IPC.

Important symbols/configuration: `start_io_thread`, `io_thread`, `kernel_fd`, polling helpers, and `UBD_REQ_BUFFER_SIZE`.

Dependencies/integration: split between `ubd_kern.c` and `ubd_user.c`.

Risks/study notes: this interface is ABI-like within UML because request pointers are exchanged over a pipe to a helper thread.

## `sources/bpf-next/arch/um/drivers/ubd_kern.c`
Purpose: main UML block-device driver, including device configuration, COW/backing-file management, blk-mq request submission, helper-thread IPC, and the host-side I/O loop that actually services requests.

Important symbols/configuration: `struct ubd`, `struct cow`, `struct io_thread_req`, and `struct io_desc`; boot config parsing in `ubd_setup_common()` supports flags `r/s/d/c/t` and optional `cow,backing,serial`; `ubd_open_dev()` opens backing/COW files and loads the bitmap; `ubd_add()` registers blk-mq disks and sysfs `serial`; `ubd_queue_rq()` packages requests for the helper thread; the lower half of the file is explicitly marked “not part of the kernel” and implements `do_io()` for read/write/discard/write-zeroes/flush.

Dependencies/integration: relies heavily on `cow_user.c`, `mconsole` for dynamic config/remove, platform device/sysfs registration, and a helper thread started from `ubd_user.c`.

Risks/study notes: this file mixes kernel and helper-thread code in one translation unit; the boundary comment is important because code below it must not call kernel primitives. Request completion uses pointer IPC over a nonblocking pipe and partial-read handling (`bulk_req_safe_read()`), so alignment/atomicity assumptions matter. Some error paths intentionally map host errno to block-layer status rather than propagate raw negative values.

## `sources/bpf-next/arch/um/drivers/ubd_user.c`
Purpose: starts the UBD helper thread and provides poll helpers for its IPC pipe.

Important symbols/configuration: `start_io_thread()` creates a nonblocking pipe pair, stores `kernel_fd`, and launches `io_thread`; `ubd_read_poll()`/`ubd_write_poll()` wrap `poll()` on the kernel/helper pipe.

Dependencies/integration: used only by `ubd_kern.c`.

Risks/study notes: helper-thread startup failure degrades to synchronous I/O mode in kernel init code. The shared `kernel_pollfd` is global and reused for both read and write polls.

## `sources/bpf-next/arch/um/drivers/vector_kern.c`
Purpose: high-performance UML network driver using vectorized `sendmmsg`/`recvmmsg` I/O and multiple transport types. It manages device creation, NAPI, per-direction queues, BPF attachment, ethtool ops, transport-specific buffering, and mconsole-driven dynamic add/remove.

Important symbols/configuration: `struct vector_device`; queue helpers `vector_enqueue`, `vector_send`, `vector_mmsg_rx`, `create_queue`, `destroy_queue`; feature parsing helpers (`get_mtu`, `get_depth`, `get_transport_options`, `get_bpf_file`, `get_bpf_flash`); netdev ops/open/close/poll/timeout; command-line parsing via `vecN:...` and late device creation in `vector_init()`.

Dependencies/integration: depends on `vector_user.h` APIs, transport formatting/verification from `vector_transports.c`, mconsole device registration, platform devices, NAPI, ethtool, and BPF helpers.

Risks/study notes: this is the densest driver in the subset. Queueing is custom and uses atomic depth plus separate head/tail locks; correctness depends on the exact producer/consumer discipline. Several failure paths call `vector_net_close()` after partial initialization, so destructor coverage is critical. There is a likely type/logic bug in `build_gre_transport_data()` in the transport file, and this driver depends on that metadata.

## `sources/bpf-next/arch/um/drivers/vector_kern.h`
Purpose: core data structures and flags for the vector network driver.

Important symbols/configuration: queue flags `VECTOR_RX`, `VECTOR_TX`, `VECTOR_BPF`, `VECTOR_QDISC_BYPASS`, `VECTOR_BPF_FLASH`; `struct vector_queue`; `struct vector_estats`; `struct vector_private` with NAPI, queue pointers, transport hooks, header buffers, BPF program, and state flags.

Dependencies/integration: included by `vector_kern.c` and `vector_transports.c`.

Risks/study notes: `vector_private` is the central contract between transport code and the generic datapath. Header sizing and `req_size` directly affect skb layout and offload behavior.

## `sources/bpf-next/arch/um/drivers/vector_transports.c`
Purpose: transport-specific header build/verify logic for vector networking. It supports GRE, L2TPv3, raw/tap/hybrid virtio-net headers, and a BESS-like no-header mode.

Important symbols/configuration: transport state structs `uml_gre_data` and `uml_l2tpv3_data`; header builders/verifiers (`*_form_header`, `*_verify_header`); transport setup functions `build_*_transport_data()`; top-level `build_transport_data()` dispatches from the parsed `transport=` option.

Dependencies/integration: consumed by `vector_kern.c`; relies on helper accessors from `vector_user.h` and virtio-net header conversion helpers.

Risks/study notes: `build_gre_transport_data()` assigns `td->sequence = false` even though `sequence` is declared `uint32_t`; that appears to be a typo for `has_sequence` and deserves scrutiny. The raw/tap/hybrid paths opportunistically enable virtio net headers and offloads, so runtime capability probing materially changes feature flags and packet ABI.
