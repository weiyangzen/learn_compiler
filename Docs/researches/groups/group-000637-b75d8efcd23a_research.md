## `sources/binutils-gdb/sim/ppc/emul_netbsd.c`
- Purpose: NetBSD/PPC syscall emulation layer for `psim`. It translates guest register arguments and guest memory layouts into host syscalls and simulator actions.
- Important symbols: `_os_emul_data` holds `vm` and syscall table; `write_stat`, `write_statfs`, `write_timeval`, `write_direntries`, `write_rusage` marshal host structs into guest byte order via `H2T` and `emul_write_buffer`; `fd_closed`/`fdbad` implement pseudo-closing of FDs `0..2`.
- Syscall surface: implemented handlers include `read`, `write`, `open`, `close`, `break`, identity queries, `dup*`, `fcntl`, `gettimeofday`, `getrusage`, `fstatfs`, `stat`/`fstat`/`lstat`, `getdirentries`, `lseek`, `__syscall`, and a very narrow `__sysctl`. `netbsd_descriptors` is the ABI dispatch table.
- Configuration/dependencies: heavily gated by `HAVE_*` feature macros and `WITH_NetBSD_HOST`; depends on `emul_generic.h`, VM/device helpers, register accessors, and host headers like `sys/sysctl.h`, `sys/mount.h`, `sys/resource.h`.
- Integration role: `emul_netbsd_create` configures the Open Firmware tree, stack, PC/SP/MSR, binary mapping, and binds `emul_netbsd_syscalls`; `emul_netbsd_system_call` dispatches on guest `gpr[0]`; `emul_netbsd` exports the OS personality.
- Risks: many syscalls are stubbed; `do_sigprocmask` fakes success instead of manipulating masks; `do_kill` halts the CPU rather than forwarding a host signal; `do_ioctl` only supports void/no-arg requests; `do_lstat` writes `struct stat` even on failure, so guest memory may receive uninitialized data; `open` flag translation is hardcoded to old NetBSD values; `__sysctl` only handles `CTL_HW.HW_PAGESIZE` and hardcodes `8192`.
- Study notes: this file is ABI glue, not generic POSIX emulation. The most important reading path is `emul_netbsd_system_call -> emul_do_system_call -> do_* handlers`, then the struct writers for guest-visible layout.

## `sources/binutils-gdb/sim/ppc/emul_netbsd.h`
- Purpose: tiny declaration header exporting the NetBSD emulation personality.
- Important symbols: `extern const os_emul emul_netbsd;`.
- Dependencies: relies on `os_emul` being defined before inclusion, likely through broader simulator headers.
- Integration role: lets the emulator registry/linker reference the NetBSD implementation without exposing internal helpers.
- Risks: none in isolation; correctness depends entirely on matching the definition in `emul_netbsd.c`.
- Study notes: this is a boundary header, useful mainly for locating where the NetBSD OS personality is wired in.

## `sources/binutils-gdb/sim/ppc/emul_unix.c`
- Purpose: shared Unix emulation code plus Solaris/PPC and Linux/PPC personality implementations layered on top of common helpers.
- Important symbols: common `_os_emul_data`, `fd_closed`/`fdbad`, `do_unix_*` handlers, `emul_unix_create`; ABI conversion structs `unix_timeval`, `unix_timezone`, `unix_rusage`, `solaris_stat`, `linux_stat`, Solaris/Linux termio/termios structs.
- Solaris side: `convert_to_solaris_stat`, `convert_to_solaris_termio`, `convert_to_solaris_termios`, `do_solaris_ioctl`, `solaris_descriptors`, `emul_solaris`.
- Linux side: `convert_to_linux_stat`, `convert_to_linux_termio`, `convert_to_linux_termios`, `do_linux_ioctl`, `linux_descriptors`, `emul_linux`.
- Configuration/dependencies: extensive `HAVE_*` probing for host syscall/termio support; depends on `emul_generic.h`, device/tree helpers, host libc/syscall headers, and code-generation-style endian helpers like `H2T_4`.
- Integration role: provides generic host-backed syscalls and ABI reformatting for guests whose struct layouts differ from the host; `emul_solaris_create`/`emul_linux_create` reuse the same VM/stack initialization path.
- Risks: `do_unix_gettimeofday` writes timezone data to `tv` instead of `tz`, which looks like a real bug; `do_unix_getrusage` serializes from `host_rusage2` even for `SELF`/`CHILDREN`, so data can be wrong or uninitialized; `do_unix_lseek` uses 32-bit-style argument/return handling; many syscall table entries are no-ops; `do_unix_open` passes guest flags straight to the host, unlike NetBSD’s explicit translation.
- Study notes: this file mixes three concerns: common syscall shims, Solaris ABI marshaling, and Linux ABI marshaling. Read common helpers first, then the OS-specific descriptor tables and struct converters.

## `sources/binutils-gdb/sim/ppc/emul_unix.h`
- Purpose: declaration header for Unix-derived OS personalities supported here.
- Important symbols: `extern const os_emul emul_solaris;` and `extern const os_emul emul_linux;`.
- Dependencies: assumes `os_emul` is already defined.
- Integration role: exposes the two personalities to the rest of the simulator without leaking implementation details.
- Risks: none visible here.
- Study notes: use this as the index into `emul_unix.c`; there is no generic `emul_unix` export, only concrete Solaris/Linux personalities.

## `sources/binutils-gdb/sim/ppc/events.c`
- Purpose: simulator event queue implementation with cycle-based scheduling and a secondary signal-safe holding queue.
- Important symbols: `event_entry`, `event_queue`, `event_queue_schedule`, `event_queue_schedule_after_signal`, `event_queue_deschedule`, `event_queue_tick`, `event_queue_process`, `event_queue_time`; `sim_events_poll` periodically calls `sim_io_poll_quit`.
- Time model: queue time is represented by `time_of_event` plus `time_from_event`; current time is `time_of_event - time_from_event`. Events are stored sorted by absolute `time_of_event`.
- Dependencies: `basics.h`, `events.h`, tracing/assertion infrastructure, `sigprocmask` when available, `sim_io_poll_quit`.
- Integration role: drives deferred simulator actions and host I/O polling; `event_queue_init` always seeds a polling event so the queue never becomes permanently empty during normal use.
- Risks: comment explicitly notes absolute time overflow beyond roughly `2^62`; signal handling is only masked around held-queue splicing, so this is signal-safe but not generally thread-safe; correctness depends on callers using `tick` and `process` in the intended two-phase order.
- Study notes: the critical logic is `insert_event_entry` plus `update_time_from_event`. `schedule_after_signal` stores a delta in `time_of_event` temporarily, then `event_queue_tick` converts it into a real absolute insertion.

## `sources/binutils-gdb/sim/ppc/events.h`
- Purpose: public API for the PPC simulator event queue.
- Important symbols: `event_handler`, constructors/init, schedule/deschedule calls, `event_queue_tick`, `event_queue_process`, `event_queue_time`.
- Dependencies: relies on opaque `event_queue` and `event_entry_tag` typedefs coming from included simulator headers; uses `int64_t`.
- Integration role: separates event consumers from the internal linked-list implementation in `events.c`.
- Risks: API contract is implicit; users must know to call `tick` before `process` when an event becomes due.
- Study notes: the header intentionally hides queue internals, so behavioral details must be learned from `events.c`.

## `sources/binutils-gdb/sim/ppc/filter-ppc.c`
- Purpose: small string utility for checking whether a flag token appears in a comma-separated list.
- Important symbols: `it_is(const char *flag, const char *flags)`.
- Dependencies: only `string.h` and its local header.
- Integration role: reused by generator code such as `gen-icache.c` to test instruction/function flags like `"internal"`.
- Risks: exact-token matching only; it does not trim whitespace, handle escaping, or tolerate malformed comma lists.
- Study notes: matching logic is simple: compare prefix with `strncmp`, then require the next char to be `,` or `\0`.

## `sources/binutils-gdb/sim/ppc/filter-ppc.h`
- Purpose: header for the comma-separated flag membership helper.
- Important symbols: declaration of `it_is`.
- Dependencies: none beyond standard C declarations.
- Integration role: lightweight shared utility interface for code generators and other PPC simulator sources.
- Risks: none in the header itself.
- Study notes: name is generic but behavior is narrow and token-based.

## `sources/binutils-gdb/sim/ppc/gdb-sim.c`
- Purpose: GDB-facing register access bridge for the PPC simulator.
- Important symbols: `sim_spr_register_name`, `regnum2name`, `sim_fetch_register`, `sim_store_register`.
- Core behavior: `regnum2name` maps GDB register numbers to psim register names for GPRs, FPRs, vector registers, segment registers, special registers, and all SPR numbers `0..1023`; SPR naming is delegated to `spr_is_valid`/`spr_name`.
- Dependencies: `psim.h`, `options.h`, `registers.h`, simulator callback headers, `sim/sim-ppc.h`, and the global `simulator` handle plus `psim_read_register`/`psim_write_register`.
- Integration role: this is the ABI boundary between GDB’s numeric register model and psim’s string-based register access layer.
- Risks: the giant manual switch is brittle and easy to desynchronize from register enum definitions; `length` is ignored in both fetch/store; invalid-register behavior is inconsistent (`-1` for fetch, `0` for store).
- Study notes: the file is mostly lookup plumbing. The high-value logic is at the bottom where GDB calls get turned into `psim_*_register` operations.

## `sources/binutils-gdb/sim/ppc/gen-icache.c`
- Purpose: code generator that emits instruction-cache support code for psim’s decoder/semantic pipeline.
- Important symbols: `print_icache_declaration`, `print_icache_definition`, `print_icache_body`, `print_icache_struct`, `print_icache_internal_function_*`; helpers `print_icache_extraction`, `print_icache_function`, and the local `icache_tree`.
- Configuration knobs: behavior is driven by global generation flags such as `generate_expanded_instructions`, `generate_with_icache`, `generate_with_semantic_icache`, `generate_with_direct_access`, `generate_with_insn_in_icache`, plus `icache_size`.
- Dependencies: many generator-side modules, including `lf*` output helpers, instruction tables/fields/opcodes, cache rules, semantic/decoder generators, and the flag matcher `it_is`.
- Integration role: builds emitted C for per-instruction icache populate functions, optional inline semantics, and the `idecode_cache` struct layout keyed by instruction form and extracted fields.
- Risks: output correctness depends on consistent metadata across instruction tables, cache rules, and expanded bits; `print_icache_extraction` uses string-prefix conventions like `*_is_<const>` for constant compares, which is fragile; macro-based direct access mode emits `#define`/`#undef` aliases, so scope and naming collisions matter.
- Study notes: follow the generation flow in this order: `print_icache_struct` for layout, `print_icache_body` for field extraction policy, `print_icache_function` for the emitted decode routine. The `icache_tree` is just a sorted field collector used to shape the union members.

## `sources/binutils-gdb/sim/ppc/gen-icache.h`
- Purpose: interface for icache code generation.
- Important symbols: `icache_decl_type`, `icache_body_type`, `print_icache_body`, declaration/definition handlers, internal-function emitters, and `print_icache_struct`.
- Dependencies: generator-side types such as `lf`, `insn`, `insn_bits`, `cache_table`, `insn_handler`, and `function_handler`.
- Integration role: lets the rest of the code-generation pipeline invoke icache-specific emitters without depending on `gen-icache.c` internals.
- Risks: the header exposes a wide interface but not the required global flag context, so callers must already obey generator invariants.
- Study notes: the enums are the key abstraction here: one axis controls whether locals are declared/defined/undefined, the other controls whether values come from or go into the icache.
