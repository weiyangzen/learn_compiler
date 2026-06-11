## `sources/binutils-gdb/gdb/selftest-arch.c`
Purpose: generates GDB selftests that run once per known `gdbarch`, behind `#if GDB_SELF_TEST`.

Important symbols: `skip_arch` hard-codes excluded PowerPC variants due to `PR 19797`; `foreach_arch_test_generator` enumerates `gdbarch_printable_names()`, builds `gdbarch_info` via `bfd_scan_arch`, wraps each test in a lambda, and synthesizes stable test IDs; `register_test_foreach_arch` plugs the generator into the selftest registry; `reset` clears register/frame caches; `selftest_skip_warning_arch` suppresses known noisy architectures.

Dependencies: `gdbsupport/selftest.h`, `selftest-arch.h`, `arch-utils.h`, `gdbarch_find_by_info`, `registers_changed`, `reinit_frame_cache`, `bfd_scan_arch`, and `gdbarch_bfd_arch_info`.

Integration role: this is infrastructure for architecture-wide regression coverage. Test authors register one callback and get per-arch instantiations automatically, with cache reset after each run.

Risks: skipped architectures are manually curated and may hide regressions indefinitely; ID-generation logic depends on `bfd_arch_info->arch_name` and printable names staying consistent; lambdas capture `info` by value, so any future non-trivial lifetime in `gdbarch_info` would matter.

Study notes: pay attention to how duplicate-ish names are normalized (`arm::arm`, `avr::avr:1` avoidance). This file is a good entry point for GDB’s selftest registration pattern.

## `sources/binutils-gdb/gdb/selftest-arch.h`
Purpose: public interface for per-architecture selftest registration.

Important symbols: `self_test_foreach_arch_function` typedef defines the callback signature; `register_test_foreach_arch` exposes the lazy generator registration; `selftest_skip_warning_arch` exposes the warning-suppression helper.

Dependencies: forward use of `struct gdbarch` and `std::string`; implementation lives in `selftest-arch.c`.

Integration role: lets other selftest units declare “run this test for every architecture GDB supports” without duplicating enumeration logic.

Risks: the header does not include `<string>`, so consumers rely on transitive includes; this is common in GDB but brittle.

Study notes: very small API surface; pair it directly with `selftest-arch.c`.

## `sources/binutils-gdb/gdb/sentinel-frame.c`
Purpose: implements the sentinel frame unwinder, the synthetic innermost terminator of GDB’s frame chain.

Important symbols: `frame_unwind_cache` stores only a `regcache *`; `sentinel_frame_cache` allocates it on the frame obstack; `sentinel_frame_prev_register` reads previous-register values directly from the current regcache after asserting the frame ID is sentinel; `sentinel_frame_prev_arch` returns the architecture from the regcache; `sentinel_frame_this_id` deliberately traps with `internal_error`; `sentinel_frame_unwind` registers the unwinder vtable.

Dependencies: `regcache`, frame-obstack allocation helpers, `frame-unwind.h`, `inferior.h`, `get_frame_id`, `is_sentinel_frame_id`, `default_frame_unwind_stop_reason`.

Integration role: provides the base case for unwinding from live registers into the first real frame. The sentinel frame never has its own meaningful ID; it exists to manufacture the caller’s view.

Risks: `sentinel_frame_this_id` is a hard failure if invoked unexpectedly, so callers must preserve the intended control flow; cache only stores the regcache pointer, so correctness depends on regcache lifetime matching frame use.

Study notes: this is minimal by design. Compare with ordinary unwinder implementations to understand how special the sentinel case is.

## `sources/binutils-gdb/gdb/sentinel-frame.h`
Purpose: declares the sentinel-frame API and exported unwinder object.

Important symbols: `sentinel_frame_cache` primes unwind cache from a `regcache`; `sentinel_frame_unwind` exports the single legacy unwinder instance.

Dependencies: forward declarations for `frame_unwind` and `regcache`; implementation is in `sentinel-frame.c`.

Integration role: used by frame code that needs to seed unwinding from raw register state.

Risks: comments imply a single sentinel-frame type; any future variants would require API expansion.

Study notes: this header is tiny; the real behavior is in the unwinder callbacks.

## `sources/binutils-gdb/gdb/ser-base.c`
Purpose: generic shared implementation for serial transports: buffered reads, async event-loop integration, error-stream draining, and default no-op tty/line-control operations.

Important symbols: `reschedule` is the core async state machine around `FD_SCHEDULED`, `NOTHING_SCHEDULED`, and timer IDs; `fd_event` fills the input FIFO via `ops->read_prim`; `push_event` repeatedly nags clients until buffered input is drained; `generic_readchar` centralizes FIFO/sticky-error handling; `do_ser_base_readchar` does synchronous waiting via `interruptible_select`; `ser_base_read_error_fd` forwards side-channel stderr to `gdb_stderr`; `ser_base_async` toggles event handlers.

Dependencies: GDB event loop (`add_file_handler`, `create_timer`, `delete_timer`), `serial.h`, `event-top.h`, host `select`/time APIs, `deprecated_ui_loop_hook`, transport-specific `serial_ops` low-level methods.

Integration role: most serial backends delegate their high-level read/write/async behavior here and only provide OS- or transport-specific primitives like `read_prim`, `write_prim`, and availability probes.

Risks: async behavior depends on careful `bufcnt` semantics, with negative values used as sticky EOF/error codes; the error-fd path assumes nonblocking or an `avail` callback; comments note some dead/legacy timeout behavior and dependence on deprecated UI hooks.

Study notes: this is the backbone of GDB’s serial abstraction. Understand `bufcnt`, `bufp`, and `async_state` first; backend files mostly plug into this machinery.

## `sources/binutils-gdb/gdb/ser-base.h`
Purpose: declarations for the shared serial-base helpers.

Important symbols: `generic_readchar`, `ser_base_readchar`, `ser_base_write`, async toggling, flush/send-break/raw/tty-state/parity/stopbits/drain helpers.

Dependencies: `serial.h` for `struct serial` and `serial_ttystate`.

Integration role: backend drivers include this header to reuse the common serial implementation instead of reimplementing buffering and default operations.

Risks: function naming is generic; misuse is possible if a backend lacks the required low-level callbacks expected by `ser_base_readchar` and `ser_base_write`.

Study notes: read this alongside `serial_ops` in `serial.h` and the implementations in `ser-base.c`.

## `sources/binutils-gdb/gdb/ser-event.c`
Purpose: implements a selectable event object inside the serial abstraction, using a self-pipe on POSIX and a wrapped Windows event on Win32.

Important symbols: `serial_event_state` stores either `write_fd` or a Windows `HANDLE`; `serial_event_open/close` create and tear down the platform object; `serial_event_wait_handle` exposes the real event handle on Windows; `serial_event_ops` is an internal-only `serial_ops` table; `make_serial_event`, `serial_event_fd`, `serial_event_set`, and `serial_event_clear` are the public API.

Dependencies: `serial.h`, `ser-event.h`, `gdbsupport/filestuff.h`, `gdbsupport/eintr.h`, platform file/event APIs, `serial_open_ops`.

Integration role: lets GDB wake `select`/poll style loops in a race-free way, especially for deferred work from signal handlers or internal wakeups.

Risks: POSIX `serial_event_set` writes a byte without handling full-pipe cases; repeated sets can coalesce or eventually fail silently depending on caller expectations. Windows depends on the serial layer’s special `wait_handle` path because the exposed fd is intentionally dummy-only.

Study notes: the “serial” naming is slightly misleading here; this is an event-loop primitive implemented on top of the serial interface framework.

## `sources/binutils-gdb/gdb/ser-event.h`
Purpose: public API for a race-free selectable event object.

Important symbols: opaque `struct serial_event`; constructors and operations `make_serial_event`, `serial_event_fd`, `serial_event_set`, `serial_event_clear`.

Dependencies: implementation in `ser-event.c`.

Integration role: gives callers a portable “wake the event loop” primitive that can be waited on like a readable fd.

Risks: contract is intentionally narrow: only readability is meaningful, not general read/write semantics.

Study notes: comments describe the intended self-pipe-style usage clearly.

## `sources/binutils-gdb/gdb/ser-go32.c`
Purpose: DOS/GO32 serial backend for hardwired UARTs, using direct port I/O and DPMI interrupt handlers.

Important symbols: extensive NS16550 register/bit definitions; `dos_ttystate` models per-port hardware/software state including circular RX buffer and error counters; `dos_comisr` is the interrupt service routine; `dos_hookirq/dos_unhookirq` install DPMI handlers; `dos_open/close/readchar/write/setbaudrate/setstopbits/sendbreak` implement the backend; `dos_ops` registers the `"hardwire"` interface; `INIT_GDB_FILE` installs the backend plus `set/show com[1-4]{base,irq}` and `info serial`.

Dependencies: DOS headers (`dos.h`, `go32.h`, `dpmi.h`), direct I/O functions, GDB CLI command registration, the shared `serial_ops` framework.

Integration role: platform-specific transport for legacy DOS-hosted GDB builds, bypassing Unix/Win32 APIs entirely.

Risks: heavy reliance on direct hardware access, global mutable port/interrupt tables, busy waits, and invented pseudo-fd values; comments explicitly call the fd invention a “Bad Idea”; interrupt and buffer correctness are timing-sensitive.

Study notes: mostly historically important. Useful if studying how serial backends can diverge radically while still fitting `serial_ops`.

## `sources/binutils-gdb/gdb/ser-mingw.c`
Purpose: Windows serial/terminal/pipe/socket backend suite, including overlapped COM I/O, emulated waitable console/pipe/file handling, and Windows-specific TCP integration.

Important symbols: `ser_windows_state` for COM overlapped reads; `ser_windows_*` functions implement real serial-port operations; `ser_console_state` plus select-thread helpers emulate waitable descriptors for console, file, and pipe handles; `pipe_state` wraps `pex` subprocess pipes; `net_windows_state` integrates Winsock events; `hardwire_ops`, `tty_ops`, `pipe_ops`, and `tcp_ops` register distinct transport types.

Dependencies: Win32 APIs, Winsock, `_open_osfhandle`, `_kbhit`, `pex`, `ser-base.h`, `ser-tcp.h`, GDB command/argv helpers.

Integration role: this is the main Windows host transport layer. It adapts Windows’ handle/event model to GDB’s serial abstraction and to `gdb_select`’s waiting semantics.

Risks: substantial concurrency complexity in select threads and event handshakes; multiple custom wait paths exist for console, pipe, file, and socket descriptors; `CancelIo` is dynamically loaded for legacy compatibility; ownership of `scb->state` varies by transport subtype, so lifetime bugs would be easy to introduce.

Study notes: break it into three subsystems when reading: COM port I/O, generic descriptor wait emulation, and subprocess/network transports. The select-thread state machine is the key concept.

## `sources/binutils-gdb/gdb/ser-pipe.c`
Purpose: Unix pipe transport that runs a child command behind the `"pipe"` serial interface.

Important symbols: `pipe_state` stores child `pid`; `pipe_open` creates data and stderr socketpairs, forks via `vfork`, rewires child stdin/stdout/stderr, execs the user shell with `-c`, and stores the parent ends in `scb->fd` and `scb->error_fd`; `pipe_close` attempts graceful child shutdown with timeout then `SIGTERM`; `gdb_pipe` creates a generic local socketpair-backed pipe; `pipe_ops` registers the backend.

Dependencies: `ser-base.h`, `ser-unix.h`, `gdb_vfork.h`, socketpair helpers, signal handling, shell lookup (`get_shell`), fd cleanup (`close_most_fds`), timeout waiting helpers.

Integration role: supports `target remote |command` style workflows and generic serial-pipe creation on Unix-like hosts.

Risks: function signature `pipe_open` is `void`, but the `#if !HAVE_SOCKETPAIR` branch does `return -1;`, which is a visible oddity and suggests preprocessor-only dead-path handling; child lifecycle management is best-effort; global `SIGPIPE` is ignored process-wide.

Study notes: stderr side-channel forwarding is important because `ser-base.c` knows how to consume `error_fd`.

## `sources/binutils-gdb/gdb/ser-tcp.c`
Purpose: TCP serial transport for Unix-like systems, plus shared socket helpers used on Windows.

Important symbols: configurable `tcp_auto_retry` and `tcp_retry_limit`; `wait_for_connect` polls connection progress while keeping the UI responsive; `try_connect` performs nonblocking connect + `getsockopt(SO_ERROR)` completion; `net_open/net_close/net_read_prim/net_write_prim` are the shared socket transport core; `ser_tcp_send_break` sends Telnet IAC BREAK; Unix-only `tcp_ops` registers the `"tcp"` backend; `INIT_GDB_FILE` adds `set/show tcp auto-retry` and `connect-timeout`.

Dependencies: `ser-base.h`, `ser-tcp.h`, connection-spec parsing, socket APIs, `interruptible_select`, CLI set/show framework, platform-specific error handling.

Integration role: provides remote TCP transport for GDB’s serial abstraction and shared primitives for the MinGW backend.

Risks: retry behavior is stateful and depends on polling cadence; connect logic treats `ECONNREFUSED` specially; socket setup flips nonblocking on for connect then back off, so future changes must preserve that sequence.

Study notes: this file is a good example of transport code that separates platform-independent connect policy from backend registration.

## `sources/binutils-gdb/gdb/ser-tcp.h`
Purpose: shared declarations for TCP socket transport helpers.

Important symbols: `net_open`, `net_close`, `net_read_prim`, `net_write_prim`, `ser_tcp_send_break`.

Dependencies: consumed by `ser-tcp.c` and `ser-mingw.c`.

Integration role: lets the Windows backend reuse the common socket read/write/open logic while providing its own wait-handle integration.

Risks: header is intentionally low-level; callers must still supply surrounding `serial_ops` behavior.

Study notes: tiny interface, mainly useful for backend composition.

## `sources/binutils-gdb/gdb/ser-uds.c`
Purpose: Unix-domain socket transport registered under `"local"`.

Important symbols: `uds_open` validates `sun_path` length, creates an `AF_UNIX` stream socket, and connects; `uds_close`, `uds_read_prim`, `uds_write_prim` are straightforward wrappers; `uds_ops` registers the transport.

Dependencies: `serial.h`, `ser-base.h`, `<sys/socket.h>`, `<sys/un.h>`.

Integration role: `serial_open` uses filesystem `stat` to route socket-path names here on non-Windows hosts.

Risks: `strncpy` is safe only because the struct is pre-zeroed and length is bounded first; no async-specialized logic beyond what `ser-base.c` provides.

Study notes: very small transport, useful as the simplest example of a non-device `serial_ops` implementation.

## `sources/binutils-gdb/gdb/ser-unix.c`
Purpose: Unix hardwired serial-port backend and shared fd-based primitive read/write helpers.

Important symbols: `hardwire_ttystate` stores `termios`; `hardwire_open/raw/get/set tty state/flush/send_break/setbaudrate/setstopbits/setparity` implement termios-based serial control; `baudtab`, `rate_to_code`, and custom-baud helpers handle standard and arbitrary baud rates across POSIX/Linux/Darwin variants; `hardwire_ops` registers `"hardwire"`; `ser_unix_read_prim` and `ser_unix_write_prim` are reusable low-level fd helpers; `INIT_GDB_FILE` installs the backend and optional `set/show remoteflow`.

Dependencies: `termios`, `ioctl`, optional Linux `BOTHER` / Darwin `IOSSIOSPEED` / POSIX arbitrary-speed support, `ser-base.h`, CLI registration, `scoped_ignore_sigttou`.

Integration role: primary Unix serial-device implementation; also exports reusable raw read/write functions consumed by other Unix transports like `ser-pipe.c`.

Risks: baud-rate support fans out over several compile-time feature probes and host-specific code paths; `hardwire_raw` logs failures but continues; flow-control support depends on optional macros and may vary by host libc/kernel headers.

Study notes: the custom-baudrate logic is ABI/toolchain-sensitive and worth reading carefully if debugging host portability issues.

## `sources/binutils-gdb/gdb/ser-unix.h`
Purpose: declarations for Unix fd-based primitive serial operations.

Important symbols: `ser_unix_read_prim`, `ser_unix_write_prim`.

Dependencies: implemented in `ser-unix.c`.

Integration role: allows Unix backends that are fundamentally “fd plus read/write” to reuse common low-level primitives.

Risks: intentionally narrow API; buffering/async semantics still come from `ser-base.c`.

Study notes: read together with `serial_ops.read_prim/write_prim`.

## `sources/binutils-gdb/gdb/serial.c`
Purpose: central implementation of GDB’s serial abstraction: backend registry, open/close/refcounting, logging/debugging, synchronous API wrappers, async toggling, and CLI configuration.

Important symbols: `serial_ops_list` backend registry; `serial_open` selects `"pipe"`, `"tcp"`, `"local"`, or `"hardwire"` based on name syntax and socket `stat`; `new_serial` initializes `struct serial`; `serial_readchar` and `serial_write` wrap backend calls with logging/debug traces; `serial_async` manages callback registration and mode changes; `serial_pipe` builds a paired serial pipe; `INIT_GDB_FILE` registers `set/show serial baud`, `parity`, `remotelogfile`, `remotelogbase`, and debug controls.

Dependencies: `serial.h`, CLI helpers, backend registration via `serial_add_interface`, UI file/logging helpers, Windows wait-handle helpers under `USE_WIN32API`.

Integration role: every transport backend plugs into this layer through `serial_ops`. Higher-level remote protocols talk to `struct serial` rather than OS-specific APIs.

Risks: backend selection is syntax-based and intentionally simple; global logging state is single-instance (`serial_logfp`), so concurrent serial sessions share it; close path must carefully coordinate async teardown, linked-list removal, and refcount release.

Study notes: this file defines the contract backends must satisfy. Read `struct serial` and `struct serial_ops` in `serial.h` immediately after this.

## `sources/binutils-gdb/gdb/serial.h`
Purpose: main public interface and data model for GDB’s serial subsystem.

Important symbols: `enum serial_rc` negative return codes; `struct serial` instance state including FIFO buffer, `error_fd`, async callback, and refcount; `struct serial_ops` backend vtable with optional Win32 wait-handle hooks; public APIs for open/close/read/write/raw/tty/parity/async/debug/pipe creation.

Dependencies: Win32 headers under `USE_WIN32API`; many implementations across `serial.c`, `ser-base.c`, and backend files.

Integration role: this is the stable seam between generic remote/protocol code and host/transport-specific implementations.

Risks: interface mixes exception-throwing methods (`serial_write`, some open/setbaudrate paths) with negative-status APIs (`serial_readchar`, flushes), so callers must know which model applies; `struct serial` exposes many fields used internally by helpers, making invariants cross-file and subtle.

Study notes: the comments are high value. `bufcnt` semantics and `async` hooks are especially important.

## `sources/binutils-gdb/gdb/setup.cfg`
Purpose: Python lint configuration for GDB’s Python-side code.

Important configuration: `flake8` ignores `E203`, `E501`, `E701`, `W503` to align with Black formatting conventions.

Dependencies: applies to tooling that runs `flake8`; no code dependencies.

Integration role: repository-wide developer tooling config for Python files in this subtree.

Risks: line-length and some formatting issues are intentionally not flagged, so style enforcement depends on Black rather than Flake8 alone.

Study notes: minimal config; useful only if touching Python in `gdb/`.

## `sources/binutils-gdb/gdb/sh-linux-tdep.c`
Purpose: GNU/Linux OSABI layer for Super-H targets.

Important symbols: `gregs_table` and `fpregs_table` describe `.reg` and `.reg2` corefile layouts; `sh_linux_sigtramp_cache` reconstructs signal trampoline register saves from stack layout; `sh_linux_sigreturn_init` and `sh_linux_rt_sigreturn_init` describe normal and realtime signal frames; `sh_linux_*_tramp_frame` encode instruction-pattern matchers; `sh_linux_init_abi` wires Linux solib/TLS/corefile/trampoline behavior into the SH architecture.

Dependencies: `sh-tdep.h`, Linux/solib helpers, `trad-frame`, `tramp-frame`, `glibc-tdep`, `gdbarch`.

Integration role: extends the generic SH architecture with Linux corefile register maps, shared-library conventions, TLS support, and signal-frame unwinding.

Risks: sigframe offsets are hard-coded ABI knowledge; instruction-pattern matching assumes specific Linux signal trampoline sequences; core regset sizes must stay aligned with kernel definitions.

Study notes: this is an OSABI adapter, not a full architecture file. Most SH semantics live in `sh-tdep.c`.

## `sources/binutils-gdb/gdb/sh-netbsd-nat.c`
Purpose: native NetBSD/sh register fetch/store target.

Important symbols: `sh_nbsd_nat_target` derives from `nbsd_nat_target`; `GETREGS_SUPPLIES` encodes which GDB registers `PT_GETREGS` covers; `fetch_registers` and `store_registers` round-trip through `ptrace` and `sh_corefile_{supply,collect}_regset`; `INIT_GDB_FILE` registers the native inferior target.

Dependencies: NetBSD `ptrace` and `<machine/reg.h>`, `inf-ptrace.h`, `netbsd-nat.h`, `regcache.h`, `sh-tdep.h`.

Integration role: host-native process debugging glue for NetBSD/sh, mapping kernel register structs to GDB regcache format.

Risks: only the general register set is handled here; floating-point coverage is absent in the visible code; correctness depends on the regmap matching NetBSD’s `struct reg`.

Study notes: compact example of reusing corefile regset mapping logic for live ptrace traffic.

## `sources/binutils-gdb/gdb/sh-netbsd-tdep.c`
Purpose: NetBSD/OpenBSD OSABI layer for SH corefile/register mapping and solib setup.

Important symbols: `regmap` maps ptrace/core register offsets to SH register numbers; `shnbsd_init_abi` stores the map and gregset size into `sh_gdbarch_tdep` and installs SVR4 ILP32 solib ops; `INIT_GDB_FILE` registers both NetBSD and OpenBSD OSABIs.

Dependencies: `sh-tdep.h`, `netbsd-tdep.h`, `solib-svr4.h`, `gdbarch.h`.

Integration role: augments generic SH architecture with BSD-specific core register layout and shared-library conventions.

Risks: only general registers are mapped in visible code; OpenBSD reuses the same initialization wholesale, so divergence between the two kernels would require later adjustment.

Study notes: compare the register offsets here with Linux’s tables to see how OSABI layers customize corefile interpretation.

## `sources/binutils-gdb/gdb/sh-tdep.c`
Purpose: primary Super-H architecture implementation for GDB: register naming/types, calling conventions, prologue/epilogue analysis, unwinding, corefile regset support, simulator register mapping, pseudo-register handling, and architecture initialization.

Important symbols: many register-name tables for SH variants; ABI selector `sh_active_calling_convention`; prologue analyzers/macros such as `IS_PUSH`, `IS_STS`, `sh_analyze_prologue`, and `sh_skip_prologue`; return-value and dummy-call machinery split into FPU/non-FPU paths; pseudo-register support for banked, double, and vector registers; `sh_frame_cache`, `sh_frame_unwind`, `sh_stub_unwind`; corefile regset helpers; `sh_gdbarch_init` as the main per-`bfd_mach_*` architecture constructor.

Dependencies: broad GDB architecture stack: frames, DWARF, regcache, regset, simulator register numbering, ELF/SH ABI headers, solib support, CLI command registration.

Integration role: this is the central SH target description. OSABI files layer on top of it by filling `sh_gdbarch_tdep` maps and adding Linux/BSD-specific behavior.

Risks: large amount of hard-coded instruction decoding and ABI knowledge; behavior varies significantly by `bfd_arch_info->mach`; several conventions are compiler-specific (`gcc` vs `renesas`) and partly controlled by user setting; pseudo-register conversion on little-endian SH4 is subtle due to mixed byte/word ordering.

Study notes: break reading into subsystems: register model, call ABI, unwinding, and `gdbarch` setup. The switch in `sh_gdbarch_init` is the best roadmap for variant-specific behavior.

## `sources/binutils-gdb/gdb/sh-tdep.h`
Purpose: shared SH target definitions used by core architecture code and OS/native adapters.

Important symbols: the master SH register-number enum, including pseudo-register numbers; `sh_corefile_regmap`; `sh_gdbarch_tdep` storing per-OSABI core regset layout and cached special types; declarations for `sh_corefile_supply_regset`, `sh_corefile_collect_regset`, and exported `sh_corefile_gregset`.

Dependencies: `gdbarch.h`; implemented mainly in `sh-tdep.c`.

Integration role: single source of truth for SH register numbering and SH-specific per-architecture extension data.

Risks: enum mixes raw, banked, DSP, and pseudo registers in one namespace, so consumers must know which ranges exist for a chosen machine variant.

Study notes: indispensable companion to `sh-tdep.c`; most magic register constants there come from this file.

## `sources/binutils-gdb/gdb/silent-rules.mk`
Purpose: makefile fragment implementing quiet vs verbose build output controlled by `V`.

Important configuration: when `V=0`, defines `ECHO_*` variables for standardized terse command banners, `SILENCE=@`, `SILENT_FLAG=--silent`, `SILENT_Q_FLAG=-q`, and `SILENT_ECHO=true`; otherwise leaves output verbose and `SILENT_ECHO=echo`.

Dependencies: consumed by GDB make rules.

Integration role: build-system UX helper, not runtime code.

Risks: targets must consistently use these variables for the silent mode to be effective.

Study notes: useful only when tracing how generated files or compile commands are surfaced in the build.

## `sources/binutils-gdb/gdb/sim-regno.h`
Purpose: documents the contract for mapping GDB register numbers to simulator register numbers.

Important symbols: `enum sim_regno` defines sentinel values `SIM_REGNO_DOES_NOT_EXIST` and `LEGACY_SIM_REGNO_IGNORE`; `one2one_register_sim_regno` is declared as the trivial mapper.

Dependencies: used by architecture code that integrates with simulators, such as SH’s custom `register_sim_regno` handling.

Integration role: gives `gdbarch_register_sim_regno` implementations a common convention for absent or ignored registers.

Risks: distinction between “does not exist” and legacy ignore is subtle but semantically important for simulator integration.

Study notes: tiny header, but relevant when reading `sh_dsp_register_sim_regno` and `sh_sh2a_register_sim_regno` in `sh-tdep.c`.
