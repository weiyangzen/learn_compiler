## `sources/binutils-gdb/sim/common/sim-alu.h`
- Purpose: macro-only integer ALU layer for 8/16/32/64-bit two’s-complement arithmetic, with explicit carry/borrow and signed-overflow tracking for simulator instruction semantics.
- Important symbols: `ALU{8,16,32,64}_BEGIN/SET`, arithmetic ops like `ADD`, `ADDC`, `SUBC`, `SUBB`, `NEG`, and result/status macros such as `*_HAD_CARRY_BORROW`, `*_HAD_OVERFLOW`, `*_RESULT`.
- Dependencies/integration: depends on `symcat.h` concatenation helpers and bit macros like `LSBIT32`; intended to be included from `sim-main.h`, with target code providing `ALU*_END` wrappers that commit result/status into CPU state.
- Risks: several visible macro inconsistencies look bug-prone: generic aliases use `_SET_CARRY`, `_HAD_CARRY`, `_CARRY_RESULT` while concrete macros are named `_SET_CARRY_BORROW`, `_HAD_CARRY_BORROW`, `_CARRY_BORROW_RESULT`; `ALU16_ADD` passes `alu8add_val`; `ALU64_SUBB` shifts overflow by `31` instead of `63`; 8/16-bit logical ops are stubbed via `error(...)`.
- Study notes: 8/16-bit variants track carry/overflow by widening into host ints, while 32/64-bit variants compute flags manually to avoid assuming wider host arithmetic.

## `sources/binutils-gdb/sim/common/sim-arange.c`
- Purpose: mutable address-range set implementation using a sorted linked list for updates and a balanced search tree for fast membership tests.
- Important symbols: `frob_range` performs add/delete normalization; `build_search_tree` rebuilds `ADDR_RANGE_TREE`; public entry points are `sim_addr_range_add`, `sim_addr_range_delete`, and `sim_addr_range_hit_p`.
- Dependencies/integration: uses `ADDR_RANGE`/`ADDR_SUBRANGE` from `sim-arange.h`, `address_word` from simulator basics, and libiberty allocation helpers (`ZALLOC`, `xmalloc`); this is inline-includable module code.
- Risks: every add/delete frees and rebuilds the whole tree, so updates are O(n) to O(n log n); boundary math like `start - 1` / `end + 1` can be delicate at address extremes; recursive tree free/build assumes reasonable range counts.
- Study notes: semantics merge adjacent ranges on insertion, split ranges on deletion, and keep the list canonical before tree rebuilding.

## `sources/binutils-gdb/sim/common/sim-arange.h`
- Purpose: declares the address-range data structures and inline/public API used for filtering addresses.
- Important symbols: `ADDR_SUBRANGE`, `ADDR_RANGE_TREE`, `ADDR_RANGE`, and `ADDR_RANGE_HIT_P`.
- Dependencies/integration: meant to be included via `sim-basics.h`; optionally includes `sim-arange.c` when `H_REVEALS_MODULE_P(SIM_ARANGE_INLINE)` is enabled.
- Risks: `ADDR_RANGE_HIT_P` treats `range_tree == NULL` as “everything matches”, so an uninitialized or intentionally empty range set behaves as allow-all, not deny-all.
- Study notes: this header exposes both list and tree internals, so callers can inspect ranges directly, but correctness depends on using the add/delete helpers to preserve normalization.

## `sources/binutils-gdb/sim/common/sim-assert.h`
- Purpose: simulator-local assertion macros that route failures through simulator I/O/error handling instead of plain `assert`.
- Important symbols: `SIM_ASSERT(EXPRESSION)` reports with simulator descriptor `sd`; `ASSERT(EXPRESSION)` reports with `NULL`.
- Dependencies/integration: gated by `WITH_ASSERT`; uses `lbasename` from `libiberty.h` and `sim_io_error` from `sim-io.h`.
- Risks: `SIM_ASSERT` requires an in-scope `sd` variable; when `WITH_ASSERT` is unset these macros compile to no-ops, so invariants disappear completely in non-assert builds.
- Study notes: this is meant for framework code that wants simulator-aware diagnostics rather than libc abort behavior.

## `sources/binutils-gdb/sim/common/sim-base.h`
- Purpose: central pseudo-baseclass for simulator-wide state (`struct sim_state`) and shared subsystem wiring.
- Important symbols: `sim_cia`/`CIA_ADDR` conventions, `struct sim_state`, accessor macros like `STATE_CPU`, `STATE_CORE`, `STATE_ENGINE`, and allocation APIs `sim_state_alloc_extra` / `sim_state_free`.
- Dependencies/integration: must be included after target code defines any nontrivial `sim_cia`; pulls in most common subsystems (`sim-core`, `sim-events`, `sim-engine`, `sim-cpu`, tracing, profiling, watchpoints, etc.).
- Risks: this is a large shared struct with many macro accessors, so layout/initialization order matters; `STATE_CPU` collapses to CPU 0 when `WITH_SMP` is off; `magic` is a manual corruption check, not automatic safety.
- Study notes: target ports embed this by placing `sim_cpu_base`-style state inside their CPU structs and using `arch_data` / `STATE_ARCH_DATA` for target-specific extensions.

## `sources/binutils-gdb/sim/common/sim-basics.h`
- Purpose: foundational include layer for the simulator framework’s lightweight types, enums, and common helpers.
- Important symbols: access-map enums (`read_map`, `write_map`, `exec_map`, `io_map`), access bitmasks, `object_disposition`, `transfer_type`, and `port_direction`.
- Dependencies/integration: includes `defs.h`, standard headers, then core simulator headers like `sim/sim.h`, `sim-config.h`, `sim-inline.h`, `sim-types.h`, `sim-bits.h`, `sim-endian.h`, and `sim-utils.h`.
- Risks: `min`/`max` macros are classic double-evaluation macros; `nr_maps` is fixed at `32`, so map-space expansion is compile-time constrained.
- Study notes: this header deliberately stops short of the heavier runtime objects; `sim-base.h` layers those on later.

## `sources/binutils-gdb/sim/common/sim-bits.c`
- Purpose: inline/function implementations for target-aware bit extraction, insertion, masking, and sign extension.
- Important symbols: `LSEXTRACTED`, `MSEXTRACTED`, `LSINSERTED`, `MSINSERTED`, `LSSEXT`, `MSSEXT`; size-specific helpers are generated by repeated inclusion of `sim-n-bits.h`.
- Dependencies/integration: depends on compile-time configuration in `WITH_TARGET_WORD_BITSIZE`, assertions from `sim-assert.h`, and macro definitions from `sim-bits.h`.
- Risks: semantics differ sharply for 16/32/64-bit targets because generic operations always use 64-bit numbering conventions; silent zero returns for out-of-range halves can hide mistakes.
- Study notes: the generic helpers are thin dispatch layers over the generated fixed-width implementations and enforce ordering assumptions with `ASSERT`.

## `sources/binutils-gdb/sim/common/sim-bits.h`
- Purpose: main bit-manipulation API for simulator decode/execute code, abstracting target bit numbering and target word size.
- Important symbols: `BIT*`, `MASK*`, `EXTRACTED*`, `INSERTED*`, `MOVED*`, `SEXT*`, rotations, alignment helpers, and generic aliases that flip between MSB- and LSB-based numbering via `WITH_TARGET_WORD_MSB`.
- Dependencies/integration: relies on `WITH_TARGET_WORD_MSB` and `WITH_TARGET_WORD_BITSIZE` from `sim-config.h`; optionally pulls in `sim-bits.c` for inline builds.
- Risks: macro layer is dense and shift-heavy, so misuse can produce subtle undefined behavior; `SHUFFLED(WORD,...)` expands through `_SHUFFLEDn(_word,...)`, which looks suspicious because `_word` is not a numeric width token.
- Study notes: a key convention is that generic target-width operations still use a 64-bit bit-numbering space, with 16/32-bit targets ignoring the non-native half.

## `sources/binutils-gdb/sim/common/sim-close.c`
- Purpose: default `sim_close` implementation for simulators using the common module framework.
- Important symbols: `sim_close`, optional `SIM_CLOSE_HOOK`, and CGEN shutdown hook synthesis via `XCONCAT2`.
- Dependencies/integration: coordinates `sim_module_uninstall`, `sim_io_shutdown`, `sim_cpu_free_all`, and `sim_state_free`; optionally calls target-specific CGEN close logic.
- Risks: shutdown order is fixed and assumes modules, I/O, CPUs, and state can be torn down in that sequence; no defensive null/state checks are present.
- Study notes: ports can customize pre-close behavior with `SIM_CLOSE_HOOK` rather than replacing the whole function.

## `sources/binutils-gdb/sim/common/sim-command.c`
- Purpose: generic command dispatcher for simulator CLI commands backed by common option tables.
- Important symbols: `sim_do_command`.
- Dependencies/integration: delegates to `sim_args_command` from the options layer and reports failures with `sim_io_eprintf`.
- Risks: only supports commands recognized by the option framework; ports with richer command languages must override this entry point.
- Study notes: this is intentionally minimal glue, not a parser.

## `sources/binutils-gdb/sim/common/sim-config.c`
- Purpose: runtime configuration resolution/validation for target byte order, stdio mode, environment, alignment, and optional floating-point mode.
- Important symbols: globals `current_target_byte_order`, `current_stdio`, `current_alignment`, `current_floating_point`; APIs `sim_config_default`, `sim_config`, and `sim_config_print`.
- Dependencies/integration: reads build-time macros from `sim-config.h`, program BFD metadata, and fields on `SIM_DESC`; reports problems via simulator I/O.
- Risks: configuration state is mostly process-global, not per-simulator-instance; byte-order conflicts only print warnings while stdio/alignment conflicts fail hard; the floating-point conflict path prints values with `config_alignment_to_a`, which looks like a copy/paste bug.
- Study notes: `sim_config_default` leaves `STATE_ENVIRONMENT` in `ALL_ENVIRONMENT` as an “unset” sentinel, then `sim_config` resolves final values from tree properties, BFD hints, or build defaults.

## `sources/binutils-gdb/sim/common/sim-config.h`
- Purpose: compile-time/runtime configuration contract for host endianness, target word sizes, environment modes, alignment behavior, stdio, SMP, and optional floating-point policy.
- Important symbols: `HOST_BYTE_ORDER`, `CURRENT_TARGET_BYTE_ORDER`, `WITH_XOR_ENDIAN`, `MAX_NR_PROCESSORS`, `WITH_TARGET_*BITSIZE`, `WITH_TARGET_WORD_MSB`, `enum sim_environment`, `enum sim_alignments`, and `CURRENT_*` macros.
- Dependencies/integration: consumed broadly across the simulator framework; explicitly rejects `SIM_COMMON_BUILD`.
- Risks: many defaults silently choose workable values (`32`-bit word, `MSB=0`, nonstrict alignment), so a port can build with unintended assumptions; `CURRENT_*` mixes compile-time and mutable global runtime state.
- Study notes: this header is where target modeling policy becomes preprocessor-visible, so it shapes code generation in `sim-bits`, `sim-endian`, `sim-core`, and other modules.

## `sources/binutils-gdb/sim/common/sim-core.c`
- Purpose: core memory subsystem implementing mapped RAM/device regions, per-access maps, XOR-endian translation, and variable/fixed-size memory I/O.
- Important symbols: module hooks `sim_core_install/init/uninstall`, mapping helpers, `sim_core_attach/detach`, `sim_core_read_buffer/write_buffer`, `sim_core_xor_read_buffer/write_buffer`, `sim_memory_map`, and generated fixed-width accessors via `sim-n-core.h`.
- Dependencies/integration: tied into `STATE_CORE` and per-CPU `CPU_CORE`; uses `sim_engine_halt` for faults, optional `sim-hw` callbacks for device-backed mappings, and XML memory-map output for GDB.
- Risks: CPU-specific attach/detach is explicitly unimplemented; modulo validation appears to reject small powers of two by using `sizeof(uint64_t)` as a floor-like threshold; `sim_core_xor_write_buffer` calls `sim_core_read_buffer` in its transfer path, which looks like a write-path bug.
- Study notes: mappings are ordered by `level` then address range; raw memory regions can auto-allocate aligned backing storage, while device mappings leave storage to callback handlers.

## `sources/binutils-gdb/sim/common/sim-core.h`
- Purpose: public interface and core data structures for simulator memory mapping and target-memory access.
- Important symbols: `sim_core_signals`, `SIM_CORE_SIGNAL_FN`, `sim_core_mapping`, `sim_core_common`, `sim_core`, `sim_cpu_core`, attach/detach APIs, variable-size buffer APIs, XOR-mode APIs, address translation, and generated fixed-size read/write declarations.
- Dependencies/integration: uses simulator core types (`SIM_DESC`, `sim_cpu`, `sim_cia`, `transfer_type`, `address_word`) and compile-time widths like `WITH_XOR_ENDIAN`.
- Risks: comments document strong preconditions around alignment and address wrapping; caller-visible structures expose internal layout and ordering assumptions.
- Study notes: fixed-size accessors distinguish `aligned`, `unaligned`, and `misaligned` behavior and are meant to be the hot path for instruction implementations.

## `sources/binutils-gdb/sim/common/sim-cpu.c`
- Purpose: common CPU object allocation, teardown, and PC access utilities.
- Important symbols: `sim_cpu_alloc_all_extra`, `sim_cpu_alloc_extra`, `sim_cpu_free_all`, `sim_cpu_free`, `sim_pc_get`, and `sim_pc_set`.
- Dependencies/integration: allocates `sim_cpu` plus optional target/CGEN arch payload, and is used by higher-level simulator startup/shutdown paths.
- Risks: allocation only zeroes storage and optional `arch_data`; fields like `CPU_STATE`, `CPU_INDEX`, PC hooks, and machine/model pointers must be initialized elsewhere before use.
- Study notes: `ncpus == 0` means “allocate up to `MAX_NR_PROCESSORS`”, so runtime CPU count defaults to build-time max.

## `sources/binutils-gdb/sim/common/sim-cpu.h`
- Purpose: declares the common CPU pseudo-baseclass and CPU-facing callback interfaces.
- Important symbols: `struct _sim_cpu`, register access function types, PC fetch/store hooks, tracing/debug/profile fields, CGEN integration fields, and access macros like `CPU_PC_GET`.
- Dependencies/integration: intended for inclusion from `sim-base.h`; embeds `sim_cpu_core` from the memory subsystem and links CPU objects back to simulator state.
- Risks: CPU correctness depends on target code wiring function pointers (`reg_fetch`, `pc_fetch`, etc.) before the common helpers are used; debug/profile/model fields are present unconditionally but may be partially initialized.
- Study notes: the design separates framework-managed common fields from target-specific state in `CPU_ARCH_DATA`.

## `sources/binutils-gdb/sim/common/sim-endian.c`
- Purpose: implementation of host/target/big/little-endian conversion helpers and subword split/join logic.
- Important symbols: `_SWAP_{1,2,4,8,16}` backends, generated endian helpers via `sim-n-endian.h`, plus `sim_endian_split_16` and `sim_endian_join_16`.
- Dependencies/integration: relies on `HOST_BYTE_ORDER`, target byte-order config, and simulator fixed-width types.
- Risks: conversion paths assume conventional host networking helpers when available, else fall back to manual swapping; correctness of the 128-bit-like `unsigned_16` handling depends on the simulator’s custom type layout.
- Study notes: the repeated `sim-n-endian.h` inclusion is where most size-specific conversion functions actually come from.

## `sources/binutils-gdb/sim/common/sim-endian.h`
- Purpose: public endian-conversion API plus macros for in-place conversion and host subword addressing/value extraction.
- Important symbols: `H2T_*`, `T2H_*`, `H2BE_*`, `H2LE_*`, `SWAP_*`, generic in-place macros `H2T`, `T2H`, `SWAP`, offset helpers `AH*`/`AL*`/`A*`, and value composition helpers like `U8_1`, `U16_8`.
- Dependencies/integration: built on `sim-types.h` and compile-time target word-size macros; optionally includes `sim-endian.c`.
- Risks: in-place macros skip 16-byte cases in several switch statements, so generic macro conversion is incomplete for `unsigned_16`; heavy macro use makes type mistakes easy.
- Study notes: this layer is more than endian swapping; it also standardizes how host words are decomposed/reassembled for simulator register/memory logic.

## `sources/binutils-gdb/sim/common/sim-engine.c`
- Purpose: generic stop/restart/abort engine built around `setjmp`/`longjmp` state in `sim_engine`.
- Important symbols: `sim_engine_get_run_state`, `sim_engine_set_run_state`, `sim_engine_halt`, `sim_engine_restart`, `sim_engine_abort`, `sim_engine_vabort`, `sim_engine_last_cpu_nr`, `sim_engine_next_cpu_nr`, and `sim_install_engine`.
- Dependencies/integration: uses `STATE_ENGINE(sd)` from `sim-base`, optional exception hooks, and is expected to be wrapped by simulator main-loop code that establishes the jump buffer.
- Risks: `sim_engine_last_cpu_nr` and `sim_engine_next_cpu_nr` compute indices by subtracting separately allocated `sim_cpu *` pointers, which is undefined unless CPUs are contiguous; `nr_cpus` is initialized to `MAX_NR_PROCESSORS`, not an actual allocated count.
- Study notes: if no jump buffer is active, abort/halt paths fall back to simulator I/O error reporting and process abort behavior.

## `sources/binutils-gdb/sim/common/sim-engine.h`
- Purpose: declares the engine state object and the control-flow API for halting, restarting, aborting, and running the simulator.
- Important symbols: `struct _sim_engine`, jump return codes (`sim_engine_*_jmpval`), halt/restart hooks, and `sim_engine_run` contract.
- Dependencies/integration: referenced by simulator resume loops and by subsystems like `sim-core` that need to stop execution on faults.
- Risks: default `SIM_ENGINE_HALT_HOOK` writes the supplied `cia` into the last CPU PC and is explicitly incompatible with some exception-hook schemes; callers must respect the setjmp/longjmp protocol.
- Study notes: the header documents the intended main-loop sequencing around `sim_events`.

## `sources/binutils-gdb/sim/common/sim-events.c`
- Purpose: simulator event queue and watchpoint manager, covering cycle-based timers, wallclock timers, PC watchpoints, host-memory watchpoints, and core-memory watchpoints.
- Important symbols: `sim_events_install/init/resume/suspend`, scheduling APIs, `sim_events_tick/tickn/slip/process/preprocess`, watch constructors, and internal `sim_event` queues (`queue`, `watchpoints`, `watchedpoints`, `held`).
- Dependencies/integration: uses `STATE_EVENTS(sd)`, `sim_core_read_buffer`, endian conversion macros, tracing, signal masking, and integrates tightly with the engine/main loop.
- Risks: `sim_watch_valid` has obvious copy/paste bugs for `watch_sim_le_{2,4,8}` because all three read with `WATCH_SIM(1, ...)`; `sim_events_schedule_after_signal` writes into `held[nr_held]` before overflow checking; uninstall is a stub with `FIXME`.
- Study notes: the design guarantees at least one poll event stays scheduled, so the queue should never become empty during normal operation; watchpoints are moved to a separate list so each is processed at most once per cycle.

## `sources/binutils-gdb/sim/common/sim-events.h`
- Purpose: public API and timing model documentation for the event system.
- Important symbols: `struct _sim_events`, `sim_event_handler`, scheduling/watch/deschedule APIs, tick/process helpers, and elapsed/remaining time queries.
- Dependencies/integration: used by simulator run loops and by subsystems that need deferred callbacks or conditional watch triggers.
- Risks: correctness depends on callers following the documented preprocess/tick/process sequencing; `MAX_NR_SIGNAL_SIM_EVENTS` defaults to only `2`, so signal-side scheduling capacity is intentionally tiny.
- Study notes: the header’s timeline comment is important; “delta 0” means “next queue processing point”, not “after the next instruction”.

## `sources/binutils-gdb/sim/common/sim-fpu.c`
- Purpose: software IEEE-754-like floating-point implementation used when hardware FP is absent or simulator code wants architecture-independent FP semantics.
- Important symbols: packed/unpacked conversion helpers (`pack_fpu`, `unpack_fpu`), integer conversions (`fpu2i/u`, `i2fpu/u2fpu`), arithmetic ops (`sim_fpu_add/sub/mul/div/rem/sqrt/min/max`), rounding/classification/comparison APIs, and constants like `sim_fpu_zero`, `sim_fpu_qnan`, `sim_fpu_one`.
- Dependencies/integration: built on simulator bit helpers, custom `sim_fpu` types/state from `sim-fpu.h`, and global mode state `_sim_fpu` for NaN and IEEE-754 version behavior.
- Risks: comments explicitly note no full exception-handling or global rounding-mode mechanism; comparisons and host conversions rely on host `double` representation; mode and NaN policy are process-global, not per-simulator.
- Study notes: the implementation keeps an internal normalized fraction with guard bits, then rounds/denormalizes on output; this is the core file to study for target FP instruction emulation semantics.
