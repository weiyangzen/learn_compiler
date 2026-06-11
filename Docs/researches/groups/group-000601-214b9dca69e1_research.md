## `sources/binutils-gdb/sim/common/sim-fpu.h`
- Purpose: public interface for the simulator’s software floating-point layer, using an internal unpacked `sim_fpu` representation instead of host FP hardware for portability/correctness.
- Important symbols: `sim_fpu_class`, `sim_fpu_round`, `sim_fpu_denorm`, `sim_fpu_status`, `sim_fpu_mode`, global state `_sim_fpu`, constants like `sim_fpu_zero`/`sim_fpu_qnan`, and the large API surface for packing/unpacking, arithmetic, comparisons, classification, and int/FP conversion.
- Configuration/dependencies: relies on `INLINE_SIM_FPU` from the inline framework; behavior changes with `WITH_TARGET_FLOATING_POINT_BITSIZE`, `SIM_FPU_INLINE`, `WITH_FPU_CONVERSION`, and global mode bits like `quiet_nan_inverted`.
- Integration role: central ABI for target simulators that need exact IEEE-ish semantics, NaN policy control, and target-width-specific helpers via `sim_fpu_tofp`/`sim_fpu_fpto`.
- Risks: comments say status handling is still evolving; `_sim_fpu` is global rather than per-CPU; denorm and NaN semantics are intentionally nuanced and architecture-sensitive.
- Study notes: read this together with `sim-inline.h` to understand when prototypes become inline definitions, and with `sim-fpu.c` for the real semantics.

## `sources/binutils-gdb/sim/common/sim-hload.c`
- Purpose: generic `sim_load` implementation for hardware-style simulators.
- Important symbols: `sim_load`, `sim_analyze_program`, `sim_load_file`, `STATE_PROG_BFD`, `STATE_LOAD_AT_LMA_P`, `sim_write`.
- Dependencies: BFD for object loading; simulator state macros from `sim-main.h`; memory writer supplied by `sim-hrw.c`.
- Integration role: bridges program analysis/opened BFD state to the lower-level file loader, preserving historical LMA/VMA quirks.
- Risks: backward-compatibility comment documents intentionally odd load behavior; on failure it closes `STATE_PROG_BFD` only in the NULL-result path.
- Study notes: pair with `sim-load.c` to see section iteration and actual memory transfer.

## `sources/binutils-gdb/sim/common/sim-hrw.c`
- Purpose: thin generic hardware memory read/write entrypoints.
- Important symbols: `sim_read`, `sim_write`, `sim_core_read_buffer`, `sim_core_write_buffer`, `read_map`, `write_map`.
- Dependencies: core memory subsystem from `sim-main.h`.
- Integration role: provides the callbacks used by loaders and external accesses to move bytes through the simulator core mapping layer.
- Risks: no policy here beyond assertion; semantics entirely depend on core mapping and device hooks beneath `sim_core_*_buffer`.
- Study notes: useful as the narrowest API boundary between high-level loaders/syscalls and the core memory model.

## `sources/binutils-gdb/sim/common/sim-hw.c`
- Purpose: hardware-device-tree subsystem installation, CLI handling, I/O bridging, and error/trace utilities.
- Important symbols: private `struct sim_hw`, `sim_install_hw`, `sim_hw_parse`, `sim_hw_print`, `merge_device_file`, `sim_cpu_hw_io_*`, `sim_hw_io_*`, `hw_vabort`, `hw_halt`, `do_hw_poll_read`.
- Dependencies: simulator module/options framework, hardware tree/device APIs (`hw-tree.h`, `hw-device.h`, `hw-main.h`, `hw-base.h`), callback errno state, stdio parsing helpers.
- Integration role: owns `STATE_HW(sd)`, builds the hardware tree, exposes `--hw-*` options, tracks current CPU/CIA for device-originated aborts, and routes device reads/writes between CPUs/system code and `hw_io_*`.
- Risks: CPU/CIA context is stored in mutable shared state, so correctness depends on execution model; `merge_device_file` trusts textual device descriptions; `--hw-trace` side-effects `/global-trace? true` through parsing.
- Study notes: this file is the operational glue for hardware-backed simulators; reading it after `sim-hw.h` and alongside hardware-tree implementations clarifies how devices become addressable memory mappings.

## `sources/binutils-gdb/sim/common/sim-hw.h`
- Purpose: public declarations for hardware-tree parsing/printing, abort helpers, and CPU/system hardware buffer transfers.
- Important symbols: `sim_hw_parse`, `sim_hw_print`, `sim_hw_abort`, `sim_cpu_hw_io_read_buffer`, `sim_cpu_hw_io_write_buffer`, `sim_hw_io_read_buffer`, `sim_hw_io_write_buffer`.
- Dependencies: simulator core types like `SIM_DESC`, `sim_cpu`, `sim_cia`, `unsigned_word`, and `ATTRIBUTE_*` macros.
- Integration role: header contract between generic simulator core/device code and target hardware modules.
- Risks: API exposes separate CPU-initiated and system-initiated I/O paths, so callers must choose correctly to preserve CPU/CIA context.
- Study notes: use this as the map of which helpers are intended for target code versus generic core internals.

## `sources/binutils-gdb/sim/common/sim-info.c`
- Purpose: generic `sim_info` implementation that delegates to installed modules.
- Important symbols: `sim_info`, `sim_module_info`, `STATE_VERBOSE_P`.
- Dependencies: module framework and simulator state macros.
- Integration role: standard “report simulator info” hook; combines explicit `verbose` with persistent verbose state.
- Risks: none locally; output quality depends on registered module info callbacks.
- Study notes: trivial wrapper, but important for understanding that info reporting is module-driven rather than monolithic.

## `sources/binutils-gdb/sim/common/sim-inline.c`
- Purpose: central compilation unit that conditionally includes inline-capable module `.c` files.
- Important symbols: `SIM_INLINE_C`, `SIM_INLINE_P`, `C_REVEALS_MODULE_P(...)` gates for `sim-arange.c`, `sim-bits.c`, `sim-core.c`, `sim-endian.c`, `sim-events.c`, `sim-fpu.c`, `sim-types.c`, `sim-main.c`.
- Dependencies: `sim-inline.h` macro machinery plus module source files.
- Integration role: enables whole-module visibility to the compiler for aggressive inlining and dead-code elimination.
- Risks: compile-time/resource blow-up is explicitly acknowledged in the comments; behavior is macro-configuration-heavy.
- Study notes: this file only makes sense after understanding `sim-inline.h`; it is infrastructure, not runtime logic.

## `sources/binutils-gdb/sim/common/sim-inline.h`
- Purpose: macro framework controlling whether simulator modules are declared normally, exposed as static-included code, or marked inline.
- Important symbols: mode bits `H_REVEALS_MODULE`, `C_REVEALS_MODULE`, `INLINE_GLOBALS`, `INLINE_LOCALS`, defaults like `ALL_H_INLINE`/`ALL_C_INLINE`, and per-module macros such as `INLINE_SIM_FPU`, `EXTERN_SIM_CORE_P`, `STATIC_INLINE_SIM_ENDIAN`.
- Dependencies: compiler feature macros, `ansidecl.h`, and module-specific `*_C` include guards.
- Integration role: foundational build/configuration layer that changes linkage/visibility of most common-sim code without changing source bodies.
- Risks: very macro-dense, easy to misconfigure, and comments note extreme compiler memory usage; correctness depends on subtle interactions of include order and `*_C` guard macros.
- Study notes: the long comment is effectively design documentation; it explains why headers may include `.c` files and how exported/static copies coexist.

## `sources/binutils-gdb/sim/common/sim-io.c`
- Purpose: host I/O adapter layer around `host_callback`, plus polling/printf/error utilities.
- Important symbols: `sim_io_*` wrappers, `sim_io_error`, `sim_io_poll_quit`, `sim_io_poll_read`, static `poll_quit_count`, `CURRENT_STDIO` switch.
- Dependencies: `host_callback` API, simulator stop/event control, host `fcntl`/`read` when available.
- Integration role: normalizes file, terminal, printing, and quit-poll behavior for the rest of the simulator so most code never touches host APIs directly.
- Risks: `sim_io_poll_read` reaches into callback internals (`fdmap`, `last_errno`) and toggles nonblocking flags directly; comments call this out as architectural debt.
- Study notes: important for understanding standalone-vs-GDB I/O behavior and how async interrupt polling reaches `sim_stop`.

## `sources/binutils-gdb/sim/common/sim-io.h`
- Purpose: declarations for the simulator I/O abstraction layer.
- Important symbols: wrappers for file ops, stdout/stderr/stderr-filtered printing, `sim_io_error`, `sim_io_poll_quit`, `sim_io_poll_read`, `sim_io_stat`, `sim_io_fstat`.
- Dependencies: `SIM_DESC`, stdarg, integer and stat types, `ATTRIBUTE_PRINTF`.
- Integration role: stable API boundary used across options, profiling, load, and signal code.
- Risks: `sim_io_poll_read` contract explicitly returns `-1`/EAGAIN for “not ready”, so callers need to preserve that distinction.
- Study notes: read with `sim-io.c`; the header alone shows which host services are intentionally abstracted.

## `sources/binutils-gdb/sim/common/sim-load.c`
- Purpose: standalone object-file loader that copies BFD loadable sections into simulator memory.
- Important symbols: `sim_load_file`, helpers `xprintf`, `eprintf`, `report_transfer_performance`, BFD section iteration, `sim_write_fn do_write`.
- Dependencies: BFD, host callbacks for diagnostics, target write callback supplied by caller.
- Integration role: reusable loader below `sim_load`; supports already-opened BFDs, verbose transfer reporting, and VMA/LMA selection.
- Risks: section writes ignore return value from `do_write`; `bfd_get_section_contents` return value is not checked; when no loadable sections are found the passed-in BFD is not explicitly closed here.
- Study notes: this is the actual binary ingestion path; useful when tracing how ELF/COFF contents become simulator memory.

## `sources/binutils-gdb/sim/common/sim-memopt.c`
- Purpose: command-line/configuration support for defining simulator memory regions, aliases, fills, and optional file-backed mappings.
- Important symbols: `memory_options`, `do_memopt_add`, `do_memopt_delete`, parsers `parse_size`/`parse_addr`, `memory_option_handler`, `sim_memopt_install`, `sim_dump_memory`.
- Dependencies: core memory attach/detach APIs, module/options framework, optional `mmap`, host file open/stat.
- Integration role: lets users and configs build the memory map before execution, including shadows/aliases and host-file-backed RAM.
- Risks: `fill_byte_flag` and `mmap_next_fd` are file-scope globals rather than per-simulator state; parsing accepts multiple legacy formats; mmap sizing logic is sensitive to alignment/padding and file length.
- Study notes: this is the main source for understanding simulator memory topology configuration from CLI/commands.

## `sources/binutils-gdb/sim/common/sim-memopt.h`
- Purpose: data structure and install declaration for memory-option support.
- Important symbols: `struct _sim_memopt` fields `level`, `space`, `addr`, `nr_bytes`, `modulo`, `buffer`, `munmap_length`, `alias`, `next`; `sim_memopt_install`.
- Dependencies: simulator scalar types like `unsigned_word` and `SIM_RC`.
- Integration role: stores both user-visible memory-region definitions and cleanup metadata used by `sim-memopt.c`.
- Risks: alias chains share the same `buffer`, so deletion logic must remain careful to avoid double frees.
- Study notes: compact header; the meaning of `alias` versus `next` is crucial when reading deletion/printing code.

## `sources/binutils-gdb/sim/common/sim-model.c`
- Purpose: installable model-selection subsystem mapping architectures/machs/models to CPU initialization.
- Important symbols: `sim_model_install`, `sim_model_set`, `sim_model_lookup`, `sim_mach_lookup`, `sim_mach_lookup_bfd_name`, `model_option_handler`, `sim_model_init`.
- Dependencies: BFD architecture scanning, machine/model tables from target code, module/options framework.
- Integration role: resolves user-selected `--model` or `STATE_ARCHITECTURE` into per-CPU `CPU_MACH`/`CPU_MODEL` and runs both machine-level and model-level init hooks.
- Risks: init logic assumes homogeneous multiprocessors and only checks CPU 0 against `STATE_ARCHITECTURE`; model selection mutates all CPUs when `cpu == NULL`.
- Study notes: read alongside `sim-model.h`; this is the control plane, while the header defines the data model targets must populate.

## `sources/binutils-gdb/sim/common/sim-model.h`
- Purpose: type system for architecture/machine/model descriptions and timing metadata.
- Important symbols: `UNIT`, `INSN_TIMING`, `SIM_MACH_IMP_PROPERTIES`, `SIM_MACH`, `SIM_MODEL`, accessor macros, and install/support prototypes.
- Dependencies: target-specific enums/callbacks supplied elsewhere; intended inclusion through `sim-basics.h`.
- Integration role: common schema target simulators fill out so generic code can select machines, size CPU/SCACHE structures, initialize timing/model behavior, and print names.
- Risks: comments admit timing support is not very general; consumers depend heavily on convention/macros rather than stronger typing.
- Study notes: this header explains the architecture/mach/model terminology used throughout the simulator framework.

## `sources/binutils-gdb/sim/common/sim-module.c`
- Purpose: generic module lifecycle manager for install/init/resume/suspend/uninstall/info callbacks.
- Important symbols: `early_modules`, `sim_modules_detected`, `sim_pre_argv_init`, `sim_post_argv_init`, `sim_module_install_list`, `sim_module_init`, `sim_module_resume`, `sim_module_suspend`, `sim_module_uninstall`, `sim_module_add_*`.
- Dependencies: `sim-main.h` state storage, `sim-options`, `sim-io`, libiberty allocation helpers, generated `sim_modules_detected`.
- Integration role: backbone of simulator composition; standard modules are installed first, target/detected modules later, and lifecycle ordering is controlled here.
- Risks: install failure tears down all modules; callback order is deliberate and asymmetric (init/info in install order, suspend/uninstall in reverse order), so incorrect registration assumptions can cause subtle bugs.
- Study notes: this is the best file for understanding simulator startup sequencing around `sim_open`.

## `sources/binutils-gdb/sim/common/sim-module.h`
- Purpose: declarations and list-node types for the module framework.
- Important symbols: `MODULE_*_FN` typedefs, linked-list node structs, lifecycle APIs, `struct module_list`.
- Dependencies: `sim/sim.h` for `SIM_DESC`/`SIM_RC`.
- Integration role: shared contract used by all installable subsystems such as profile, model, memory, and hardware.
- Risks: manual linked-list ownership means install/uninstall code must be disciplined; no encapsulation beyond conventions.
- Study notes: useful reference for callback ordering semantics and which lifecycle hooks exist.

## `sources/binutils-gdb/sim/common/sim-n-bits.h`
- Purpose: template header that generates N-bit bit-manipulation helpers via macro substitution.
- Important symbols: `LSMASKEDn`, `MSMASKEDn`, `LSEXTRACTEDn`, `MSEXTRACTEDn`, `LSINSERTEDn`, `MSINSERTEDn`, `ROTn`/`ROTLn`/`ROTRn`, `LSSEXTn`, `MSSEXTn`.
- Dependencies: requires `#define N`; uses `symcat.h`, `INLINE_SIM_BITS`, and mask macros like `LSMASKN`/`MSMASKN` defined elsewhere.
- Integration role: code-generation substrate for width-specific helpers (16/32/64, etc.) used by decoder/core logic.
- Risks: signed-shift semantics and macro-generated names make behavior/compiler assumptions important; requires careful include discipline with `N`.
- Study notes: read as a template, not a normal header; the `TAGS` comments indicate expected generated symbol families.

## `sources/binutils-gdb/sim/common/sim-n-core.h`
- Purpose: template generating aligned/unaligned/misaligned core memory accessors for a byte width `N` and carrier type width `M`.
- Important symbols: `sim_core_read_aligned_N`, `sim_core_read_unaligned_N`, `sim_core_read_misaligned_N`, corresponding write variants, `sim_core_trace_M`.
- Dependencies: requires `N`, optional `M`, core mapping/translation helpers, target/host endian helpers `T2H_M`/`H2T_M`/`SWAP_M`, alignment configuration macros, optional hardware-device hooks via `WITH_HW`.
- Integration role: this is the performance-critical memory access implementation behind instruction/data loads and stores, with tracing/profiling integrated inline.
- Risks: behavior varies sharply by `WITH_ALIGNMENT`, `WITH_XOR_ENDIAN`, and device mappings; mixed-alignment path aborts as “internal error”; template complexity can hide subtle byte-order issues.
- Study notes: essential file for understanding how simulator memory accesses reach RAM versus hardware devices and when alignment faults are synthesized.

## `sources/binutils-gdb/sim/common/sim-n-endian.h`
- Purpose: template generating width-specific endian conversion and word-slicing helpers.
- Important symbols: `endian_t2h_N`, `endian_h2t_N`, `swap_N`, `endian_h2be_N`, `endian_be2h_N`, `endian_h2le_N`, `endian_le2h_N`, `offset_N`.
- Dependencies: requires `N`; uses `HOST_BYTE_ORDER`, `CURRENT_TARGET_BYTE_ORDER`, `_SWAP_N`, and `INLINE_SIM_ENDIAN`.
- Integration role: low-level conversion layer reused by core-memory and possibly register/packing code to keep target-vs-host representation consistent.
- Risks: `offset_N` assumes structured multiword storage layout and asserts exact divisibility; template errors would replicate across all generated widths.
- Study notes: pair with `sim-n-core.h` to see where these helpers are consumed in hot paths.

## `sources/binutils-gdb/sim/common/sim-options.c`
- Purpose: central option/command parsing, help/version output, environment-variable injection, and command completion/matching.
- Important symbols: `sim_add_option_table`, `standard_options`, `standard_option_handler`, `sim_parse_args`, `sim_print_help`, `sim_print_version`, `sim_args_command`, `find_match`, `dup_arg_p`.
- Dependencies: getopt, BFD arch/target lists, libiberty argv helpers, simulator state/config, I/O layer.
- Integration role: unifies module-added option tables and CPU-specific options into both standalone CLI parsing and GDB-side command parsing.
- Risks: heavily stateful parsing; duplicate-option suppression is name-based and order-sensitive; command matching supports hyphen splitting and CPU prefixes, which is flexible but nontrivial to reason about.
- Study notes: this file explains most user-visible simulator CLI behavior, including how target program argv/env are separated from simulator options.

## `sources/binutils-gdb/sim/common/sim-options.h`
- Purpose: types and APIs for registering simulator options and handlers.
- Important symbols: `OPTION_HANDLER`, `DECLARE_OPTION_HANDLER`, `OPTION`, `OPTION_START`, `OPTION_VALID_P`, `OPTION_LIST`, `sim_add_option_table`, parsing/help/version APIs.
- Dependencies: `getopt.h`, simulator/module types.
- Integration role: contract used by modules like memory, hardware, model, and profile to publish options into the shared parser.
- Risks: `OPTION` aliasing rules (`doc == NULL`, hidden entries, shared `opt.val`) are subtle and easy to misuse.
- Study notes: comments here are the authoritative explanation for how synonyms and documentation rendering work.

## `sources/binutils-gdb/sim/common/sim-profile.c`
- Purpose: default profiling subsystem covering instruction counts, memory/core accesses, model timing, PC sampling, output formatting, and CLI options.
- Important symbols: `profile_options`, `set_profile_option_mask`, `sim_profile_set_option`, `profile_option_handler`, `sim_install_profile`, `profile_info`, plus many feature-gated helpers like `profile_pc_init`, `profile_print_insn`, `profile_print_model`.
- Dependencies: options/module framework, event scheduler for PC sampling, simulator/profile macros from `sim-profile.h`, optional address-range helpers, host file I/O.
- Integration role: installs profiling state into every CPU, turns CLI flags into `PROFILE_DATA` configuration, collects runtime counters via macros elsewhere, and prints summary reports.
- Risks: feature set depends on many compile-time macros; some argument parsing is loose (`atoi`, minimal validation); `gmon.out` generation assumes host-native profile data layout except for target-endian header/sample conversion.
- Study notes: best read with `sim-profile.h`; this file is mostly policy/reporting over counters collected inline in the execution/core layers.

## `sources/binutils-gdb/sim/common/sim-profile.h`
- Purpose: profiling feature flags, `PROFILE_DATA` layout, predicates, and counting macros.
- Important symbols: profile index enum, `PROFILE_USEFUL_MASK`, `WITH_PROFILE_*_P` macros, `PROFILE_DATA`, `PROFILE_*` accessors/predicates, count macros like `PROFILE_COUNT_INSN`, `PROFILE_COUNT_CORE`, `PROFILE_BRANCH_TAKEN`.
- Dependencies: compile-time `WITH_PROFILE`, target mode count macros, address-range type, stdio `FILE`.
- Integration role: shared data/control plane allowing execution, memory, and model code to increment counters without knowing reporting details.
- Risks: lots of conditional struct members/macros mean build configuration changes the data layout and available behavior materially.
- Study notes: this header defines what profiling means semantically in the common simulator; almost every profiling site uses these macros rather than calling functions.

## `sources/binutils-gdb/sim/common/sim-reason.c`
- Purpose: generic implementation of `sim_stop_reason`.
- Important symbols: `sim_stop_reason`, `STATE_ENGINE(sd)`, `sim_signal_to_gdb_signal`.
- Dependencies: engine stop state and signal translation layer.
- Integration role: converts internal engine reason/signal bookkeeping into the external stop reason API expected by GDB/frontends.
- Risks: only handles `sim_exited`, `sim_stopped`, and `sim_signalled`; unexpected reasons abort the process.
- Study notes: tiny but important boundary between engine-internal stop bookkeeping and debugger-visible reporting.

## `sources/binutils-gdb/sim/common/sim-reg.c`
- Purpose: generic register fetch/store wrappers for simulators that supply `CPU_REG_FETCH` and `CPU_REG_STORE`.
- Important symbols: `sim_fetch_register`, `sim_store_register`, `STATE_CPU(sd, 0)`.
- Dependencies: target-provided register callbacks and simulator CPU state.
- Integration role: default register access API for GDB integration, currently hardwired to CPU 0.
- Risks: explicit comment notes lack of multi-CPU support; correctness depends on callbacks interpreting buffers in target byte order.
- Study notes: useful to locate the default debugger register bridge, but real register semantics live in target-specific callbacks.

## `sources/binutils-gdb/sim/common/sim-resume.c`
- Purpose: generic resume/single-step orchestration around the engine’s setjmp/longjmp execution model.
- Important symbols: `sim_resume`, `has_stepped`, `engine->stepper`, `sim_events_schedule`, `sim_module_resume`, `sim_module_suspend`, `sim_engine_run`.
- Dependencies: event scheduler, engine state, optional `SIM_CPU_EXCEPTION_RESUME`.
- Integration role: sets up one-instruction stepping via a scheduled halt event, prepares modules, handles restart longjmps, preprocesses events, and re-enters the engine.
- Risks: depends on nonlocal control flow through `setjmp`/`longjmp`; comment preserves misspelled `siggnal`, and signal delivery intentionally happens only on first entry.
- Study notes: central control-flow file for run/resume semantics; read together with engine code and `sim-stop.c`.

## `sources/binutils-gdb/sim/common/sim-run.c`
- Purpose: minimal generic instruction execution loop for simulators using `idecode_issue` and event ticking.
- Important symbols: `sim_engine_run`, `IMEM32(cia)`, `idecode_issue`, `sim_events_tick`, `sim_events_process`, `CPU_PC_GET`/`CPU_PC_SET`.
- Dependencies: target instruction memory accessor macro and decoder/semantics infrastructure.
- Integration role: default engine loop: fetch instruction, decode/execute, then process pending events after updating PC.
- Risks: hardwired to CPU 0 and `IMEM32`; other targets likely override or depend on compatible generated macros; no explicit stop condition except event/engine longjmp path.
- Study notes: good high-level execution skeleton, but real instruction semantics are elsewhere.

## `sources/binutils-gdb/sim/common/sim-signal.c`
- Purpose: translation between simulator-internal `SIM_SIGNAL` values and host/GDB signal numbers.
- Important symbols: `sim_signal_to_host`, `sim_signal_to_gdb_signal`, Windows fallback definitions for missing host signal macros.
- Dependencies: host `<signal.h>`, GDB signal enums, simulator I/O for unknown-signal diagnostics.
- Integration role: isolates host/debugger signal mapping from engine and stop-reason code.
- Risks: mapping is partial and case-by-case; unknown values only log then fall back to `SIGHUP`/`1` or `GDB_SIGNAL_HUP`.
- Study notes: comments explain the design intent well: not all host signals are portable, and debugger-facing behavior matters more than literal host fidelity.

## `sources/binutils-gdb/sim/common/sim-signal.h`
- Purpose: declares simulator-private signal enum and translation APIs.
- Important symbols: `SIM_SIGNAL` values from `SIM_SIGNONE` through `SIM_SIGABRT`, plus `sim_signal_to_host` and `sim_signal_to_gdb_signal`.
- Dependencies: `gdb/signals.h`.
- Integration role: stable internal signal vocabulary used by stop/halt/reporting code.
- Risks: enum values are simulator-specific, not host/target ABI values; callers must translate explicitly.
- Study notes: small header, but clarifies that the sim has its own signal namespace.

## `sources/binutils-gdb/sim/common/sim-stop.c`
- Purpose: generic asynchronous stop request implementation.
- Important symbols: `sim_stop`, `control_c_simulation`, `sim_events_schedule_after_signal`, `sim_engine_halt`, `SIM_SIGINT`.
- Dependencies: event scheduler and engine halt path.
- Integration role: converts an external stop request into a queued event that halts execution at a safe point.
- Risks: stop is deferred through the event queue, so latency depends on event processing frequency in the engine loop.
- Study notes: complements `sim_io_poll_quit` and `sim_resume`; together they show how host interrupts become simulator stops.

## `sources/binutils-gdb/sim/common/sim-syscall.c`
- Purpose: generic target-system-call bridge through GDB’s `host_callback` syscall interface.
- Important symbols: `sim_syscall_read_mem`, `sim_syscall_write_mem`, `sim_syscall_multi`, `sim_syscall`, `CB_SYSCALL`, `cb_syscall`, `cb_target_to_host_syscall`.
- Dependencies: core memory buffer access, callback syscall API, engine halt APIs, trace macros.
- Integration role: packages syscall number/args plus target memory access callbacks so host-side emulation can service syscalls; handles special behavior for `exit` and `kill`.
- Risks: only certain behavior-affecting syscalls are handled specially; `kill` signal translation is still TODO; memory callbacks assume `sc->p1`/`p2` contain `SIM_DESC`/`SIM_CPU`.
- Study notes: this is the common syscall path for user/OS-emulating targets; reading with callback definitions would clarify which syscalls are actually supported.

## `sources/binutils-gdb/sim/common/sim-syscall.h`
- Purpose: public declarations for syscall helpers and the default cb_syscall memory callbacks.
- Important symbols: `sim_syscall`, `sim_syscall_multi`, `sim_syscall_read_mem`, `sim_syscall_write_mem`.
- Dependencies: forward-declared `cb_syscall` and `host_callback`, `SIM_CPU`.
- Integration role: lets target code invoke host-emulated syscalls in normalized or split-result form.
- Risks: comments note exit is handled here unlike raw `cb_syscall`; callers relying on raw callback semantics need to know that distinction.
- Study notes: concise API surface; the comments are the main behavior contract.
