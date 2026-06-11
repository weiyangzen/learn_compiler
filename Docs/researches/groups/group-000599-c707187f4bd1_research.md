## `sources/binutils-gdb/sim/common/dv-glue.c`
- Purpose: implements a simple hardware “glue” device for the simulator device tree, exposing memory-mapped output registers and interrupt-style ports that can either mirror inputs (`glue`) or apply bitwise combinational logic (`glue-and`, `glue-or`, `glue-xor`).
- Important symbols: `struct hw_glue` stores type, input/output register state, register mapping, and port counts; `hw_glue_finish` binds callbacks, parses `reg` and optional `interrupt-ranges`, allocates buffers, and selects `glue_io`/`glue_and`/`glue_or`/`glue_xor`; `dv_glue_descriptor[]` registers several names, including unimplemented ones.
- Dependencies/integration: built on `hw-main.h` services for properties, bus attachment, port events, tracing, and per-device allocation; it is configured through device-tree-style properties and connected through `int[...]` ports.
- Risks/study notes: `glue-nand`, `glue-nor`, and `glue-not` are advertised in the descriptor table but abort as unimplemented; register I/O uses `H2BE_4`/`BE2H`-style 32-bit conversions despite comments describing target-word-sized registers; `hw_glue_io_write_buffer` indexes with `% max_nr_ports` rather than `% glue->nr_outputs`, so safety depends on upstream address-range enforcement.

## `sources/binutils-gdb/sim/common/dv-pal.c`
- Purpose: models a PAL-style firmware support device that exposes reset, CPU identity/count, interrupt injection, console FIFO/status, and timer/countdown registers.
- Important symbols: register offsets are defined in the enum (`hw_pal_reset_register`, `hw_pal_int_register`, `hw_pal_countdown`, etc.); `hw_pal_device` carries console buffers, two `hw_pal_counter`s, and an attached `disk` pointer; `hw_pal_finish` installs MMIO handlers, ports, optional polled input, and marks the periodic timer.
- Dependencies/integration: uses `hw-main.h` device APIs, `sim-io.h` for console I/O, `hw-tree.h` to read `/openprom/options/smp`, and the event queue API for timer expiration via `do_counter_event`.
- Risks/study notes: the documented offsets and some code offsets disagree (`nr_cpu`/`write_status` are at `0xa`/`0x1a` in code, not `0xc`/`0x1c`); the interrupt register documentation says low byte=port and high byte=level, but the write path uses `byte[0]` as port and `byte[1]` as level; `do_counter_write` and the periodic reschedule path never store the returned event handle into `counter->handler`, so descheduling/reset semantics look broken.

## `sources/binutils-gdb/sim/common/dv-sockser.c`
- Purpose: provides socket-backed serial emulation for simulators running in `OPERATING_ENVIRONMENT`.
- Important symbols: global state `sockser_addr`, `sockser_timeout`, `sockser_listen_fd`, `sockser_fd`; module entry `sim_install_dv_sockser`; core routines `dv_sockser_init`, `connected_p`, `dv_sockser_status`, `dv_sockser_write[_buffer]`, and `dv_sockser_read`.
- Dependencies/integration: plugs into the simulator module/option framework via `sim_add_option_table`, `sim_module_add_init_fn`, and `sim_module_add_uninstall_fn`; depends on POSIX sockets, `select`, `fcntl`, and simulator I/O reporting.
- Risks/study notes: state is file-global rather than per-`SIM_DESC`, so this is not reentrant and is awkward for multi-sim or SMP-heavy setups; it is IPv4-only and uses legacy `gethostbyname`; unix-domain sockets are explicitly unsupported; write/read error handling is minimal and mostly treats failures as disconnects.

## `sources/binutils-gdb/sim/common/dv-sockser.h`
- Purpose: declares the socket-serial API and provides no-op inline stubs when `HAVE_DV_SOCKSER` is not enabled.
- Important symbols: status bits `DV_SOCKSER_INPUT_EMPTY`, `DV_SOCKSER_OUTPUT_EMPTY`, `DV_SOCKSER_DISCONNECTED`; exported functions `dv_sockser_status`, `dv_sockser_write`, `dv_sockser_write_buffer`, `dv_sockser_read`.
- Dependencies/integration: includes `sim-inline.h` and uses `SIM_DESC`; consumers can call the API unconditionally because the header supplies fallback stubs.
- Risks/study notes: the status bit names reflect the device’s internal semantics rather than standard socket readiness vocabulary, so callers need to read them carefully.

## `sources/binutils-gdb/sim/common/gdbinit.in`
- Purpose: tiny per-subdir GDB init stub that forwards to the shared simulator `.gdbinit`.
- Important symbols/configuration: single `source ../.gdbinit`.
- Dependencies/integration: assumes simulator architecture subdirs sit one level below the common `.gdbinit`.
- Risks/study notes: purely build/debug tooling; correctness depends on directory layout remaining stable.

## `sources/binutils-gdb/sim/common/genmloop.sh`
- Purpose: generates simulator execution-engine fragments `eng*.hin` and `mloop*.cin` from a sectioned input file and a large set of engine-selection options.
- Important symbols/configuration: option parsing controls `type`, `fast`, `scache`, `pbb`, `parallel`, `switch`, `cpu`, `prefix`, `infile`, and output prefixes/suffixes; `load_infile_section` shells out to the input script to inject named sections like `init`, `extract-scache`, `full-exec-pbb`; emitted macros include `WITH_FAST`, `WITH_SCACHE_PBB_*`, `HAVE_PARALLEL_INSNS`, and `WITH_SEM_SWITCH_*`.
- Dependencies/integration: tightly coupled to the CGEN-generated simulator pipeline, `mainloop.in`-style input sections, and `lineno.sh`/`sed` substitution for stable `#line` output.
- Risks/study notes: the script is a code generator, not just a wrapper, so option combinations directly change generated ABI/control flow; fast simple mode is explicitly unimplemented; several code paths rely on GCC-only label/switch support; the structure is large and stateful, so debugging generated output is easier if you map back through section names and emitted `#line` directives.

## `sources/binutils-gdb/sim/common/gennltvals.py`
- Purpose: developer helper that regenerates `target-newlib-*` constant tables used by the simulator’s host/target syscall and libc interface.
- Important symbols/configuration: `TARGET_DIRS` maps target names to port-specific syscall header directories; `extract_syms` scans headers for matching macro names and resolves their preprocessed values through `cpp`; `gentvals`, `gen_common`, and `gen_target_syscall` update skeleton files between `gennltvals: START/END` markers.
- Dependencies/integration: depends on a newlib/libgloss source tree, a working C preprocessor, and existing skeleton output files in the output directory.
- Risks/study notes: uses `subprocess.run(..., shell=True)` with a free-form `cpp` string, acceptable for a manual developer tool but not hardened; several checks are `assert`s rather than user-facing errors; marker index checks rely on truthiness, so a marker at line 0 would fail.

## `sources/binutils-gdb/sim/common/hw-alloc.c`
- Purpose: implements per-device heap tracking so allocations tied to a `struct hw` can be reclaimed automatically at device deletion.
- Important symbols: `struct hw_alloc_data` is a linked list of allocations; `hw_zalloc`, `hw_malloc`, `hw_free`, `create_hw_alloc_data`, and `delete_hw_alloc_data` are the public lifecycle hooks.
- Dependencies/integration: hangs off `me->alloc_of_hw` in `struct hw`; used by nearly every hardware subsystem through `HW_ZALLOC`/`HW_MALLOC`.
- Risks/study notes: `hw_malloc` also uses `zalloc`, so its name suggests non-zeroed allocation but behavior is zero-initialized; `delete_hw_alloc_data` repeatedly calls `hw_free`, so list integrity is critical.

## `sources/binutils-gdb/sim/common/hw-alloc.h`
- Purpose: public interface for the per-device allocator.
- Important symbols: convenience macros `HW_ZALLOC`, `HW_MALLOC`, `HW_NALLOC`, `HW_NZALLOC`; function declarations for `hw_zalloc`, `hw_malloc`, `hw_free`, and `hw_strdup`.
- Dependencies/integration: included by `hw-main.h`, so device code gets allocator helpers automatically.
- Risks/study notes: the API contract implies ownership is bound to a `struct hw`; mixing plain `malloc`/`free` with this allocator defeats automatic cleanup.

## `sources/binutils-gdb/sim/common/hw-base.c`
- Purpose: core device-construction/lifecycle logic for the simulator hardware tree.
- Important symbols: generic unit/address translators (`generic_hw_unit_decode`, `generic_hw_unit_encode`, `generic_hw_unit_address_to_attach_address`, `generic_hw_unit_size_to_attach_size`), default panic/passthrough bus methods, `hw_create`, `hw_finish`, `hw_delete`, and `do_hw_attach_regs`.
- Dependencies/integration: depends on the generated `hw_descriptors` table from `hw-config.h`; coordinates creation/deletion of alloc/property/port/event/handle/instance sub-objects; invokes descriptor-specific `to_finish`.
- Risks/study notes: this is the central object graph constructor, so descriptor registration and subsystem init order matter; `do_hw_attach_regs` walks multiple property names and auto-attaches devices to parent buses; path strings are built recursively and stored on the per-device heap.

## `sources/binutils-gdb/sim/common/hw-base.h`
- Purpose: declares the foundational hardware lifecycle and subsystem hook APIs.
- Important symbols: `hw_create`, `hw_finish`, `hw_delete`, `set_hw_delete`, plus `create_*`/`delete_*` declarations for alloc, ports, properties, events, handles, and instances.
- Dependencies/integration: included by low-level implementation files that manage `struct hw` internals.
- Risks/study notes: this header defines lifecycle boundaries, but many actual semantics live in `hw-device.h` and the subsystem sources.

## `sources/binutils-gdb/sim/common/hw-device.c`
- Purpose: implements small device helpers around the `struct hw` object model.
- Important symbols: `hw_unit_address`, variadic `hw_ioctl`, and `hw_strdup`.
- Dependencies/integration: sits on top of the object/callback layout defined in `hw-device.h`; `hw_strdup` intentionally uses the per-device allocator.
- Risks/study notes: very small file, but `hw_strdup` is relied on during `hw_create` before most higher-level initialization is finished.

## `sources/binutils-gdb/sim/common/hw-device.h`
- Purpose: primary hardware object API and `struct hw` definition.
- Important symbols: relationship/name/data macros (`hw_parent`, `hw_name`, `hw_data`, etc.), callback typedefs and setters for reset, bus attach/detach, MMIO, DMA, unit translation, ioctl, tracing, and abort/halt helpers; full `struct hw` layout.
- Dependencies/integration: included transitively by `hw-main.h` and used by all device implementations.
- Risks/study notes: the API is macro-heavy and thin over raw struct fields, so misuse is easy if callback initialization is skipped; many defaults are installed by `hw-base.c` and abort on use.

## `sources/binutils-gdb/sim/common/hw-events.c`
- Purpose: wraps the generic simulator event queue with per-device bookkeeping.
- Important symbols: `struct hw_event`, `struct hw_event_data`, `hw_event_queue_schedule[_tracef/_vtracef]`, `hw_event_queue_deschedule`, `hw_event_queue_time`, `hw_event_remain_time`, and the internal trampoline `bounce_hw_event`.
- Dependencies/integration: layered on `sim-events.h`; stores scheduled events in `me->events_of_hw` so device teardown can deschedule them automatically.
- Risks/study notes: `bounce_hw_event` removes and frees the wrapper before invoking the callback, so callbacks must not assume the event object remains valid; the optional `MAIN` test block is useful for understanding intended semantics.

## `sources/binutils-gdb/sim/common/hw-events.h`
- Purpose: public declarations for hardware-scoped event scheduling.
- Important symbols: opaque `struct hw_event`, `hw_event_callback`, scheduling/descheduling/time query APIs.
- Dependencies/integration: exposed through `hw-main.h` for use by device models like `pal`.
- Risks/study notes: tracing variants accept nullable printf-style format strings; callers must keep `struct hw *` alive until the event fires or is descheduled.

## `sources/binutils-gdb/sim/common/hw-handles.c`
- Purpose: maintains a mapping between external numeric handles and internal device/instance pointers, roughly matching Open Firmware `phandle`/`ihandle` concepts.
- Important symbols: `struct hw_handle_mapping`, `struct hw_handle_data`, lookup functions `hw_handle_ihandle2`/`phandle2` and reverse mappings `hw_handle_2ihandle`/`2phandle`, plus add/remove helpers.
- Dependencies/integration: the root device owns the handle database and children share `hw_root(hw)->handles_of_hw`; instance creation uses this for `ihandle` registration.
- Risks/study notes: mappings are allocated with plain `ZALLOC` and `delete_hw_handle_data` is empty, so lifetime is effectively process-long; external IDs monotonically increase and are not compacted after removal.

## `sources/binutils-gdb/sim/common/hw-handles.h`
- Purpose: exposes the handle mapping API.
- Important symbols: conversion/add/remove functions for both instance and device handles.
- Dependencies/integration: consumed by instance management and any code that needs to surface stable numeric handles to simulated firmware.
- Risks/study notes: the header is intentionally narrow; all handle semantics depend on the root-shared database in `hw-handles.c`.

## `sources/binutils-gdb/sim/common/hw-instances.c`
- Purpose: provides the skeleton for higher-level device instances layered on top of raw hardware devices.
- Important symbols: `struct hw_instance_data`, `set_hw_finish_instance`, `hw_instance_create`, `hw_instance_delete`, `hw_instance_call_method`, and default panic methods for read/write/seek.
- Dependencies/integration: uses the per-device allocator, simulator assertions, and handle database; instance creation registers an `ihandle` and then invokes the device-specific finish hook.
- Risks/study notes: major parts are stubbed or abort (`hw_instance_delete`, `hw_instance_call_method`, `hw_instance_interceed`), so this subsystem is only partially implemented in the visible code.

## `sources/binutils-gdb/sim/common/hw-instances.h`
- Purpose: declares the device-instance abstraction and `struct hw_instance`.
- Important symbols: `hw_finish_instance_method`, creation/deletion APIs, instance I/O/seek callback types and macros, `hw_instance_call_method`, accessors like `hw_instance_hw` and `hw_instance_path`.
- Dependencies/integration: included by `hw-main.h`; intended for devices that expose file-like or firmware-service interfaces through instances.
- Risks/study notes: the interface is richer than the implementation shown in `hw-instances.c`, so callers need to check whether a given path is actually implemented.

## `sources/binutils-gdb/sim/common/hw-main.h`
- Purpose: umbrella header for the common hardware subsystem.
- Important symbols: includes all major hardware headers, defines `hw_descriptor`, declares `do_hw_attach_regs`, `HW_IO_EOF`, `HW_IO_NOT_READY`, and the `do_hw_poll_read` interface.
- Dependencies/integration: this is the standard include for simulator device models such as `dv-glue.c` and `dv-pal.c`.
- Risks/study notes: `do_hw_poll_read` is only declared here in the provided subset, so its behavior must be learned elsewhere if you need the console-input path.

## `sources/binutils-gdb/sim/common/hw-ports.c`
- Purpose: implements named/ranged hardware ports and the edge list used to propagate events between devices.
- Important symbols: `struct hw_port_edge`, `struct hw_port_data`, `hw_port_event`, `hw_port_attach`, `hw_port_detach`, `hw_port_traverse`, `hw_port_decode`, `hw_port_encode`, and `empty_hw_ports`.
- Dependencies/integration: every device gets a `ports_of_hw` object; device-tree parsing in `hw-tree.c` wires ports using this layer.
- Risks/study notes: `hw_port_event` aborts if no edge is attached, so open outputs are treated as configuration errors; `detach_hw_port_edge` never advances through the linked list on a non-match, which would hang unless the first edge matches.

## `sources/binutils-gdb/sim/common/hw-ports.h`
- Purpose: public API for port descriptors, event delivery, and symbolic port naming.
- Important symbols: `struct hw_port_descriptor`, `hw_port_event_method`, `hw_port_event`, attach/detach/traverse helpers, and encode/decode routines.
- Dependencies/integration: consumed by device implementations to declare ports and emit/receive events.
- Risks/study notes: port numbers are model-defined integers; ranged descriptors (`name`, `number`, `nr_ports`) are what allow strings like `int0`/`int1`.

## `sources/binutils-gdb/sim/common/hw-properties.c`
- Purpose: stores, updates, and decodes typed device properties in an Open Firmware-like style.
- Important symbols: internal `struct hw_property_data`, generic add/set helpers, typed APIs for arrays/booleans/integers/regs/ranges/strings, and duplicate-property support.
- Dependencies/integration: central configuration store for `hw-tree.c` parsing and for device finish-time property reads such as `reg`, `interrupt-ranges`, and `poll?`.
- Risks/study notes: `create_hw_property_data` and `delete_hw_property_data` are empty because cleanup relies mostly on per-device allocation, but property names are allocated with plain `strdup`, so they are not reclaimed here; duplicate adds silently do nothing, which can mask config mistakes.

## `sources/binutils-gdb/sim/common/hw-properties.h`
- Purpose: declares the typed property model and property access APIs.
- Important symbols: `hw_property_type`, `struct hw_property`, `range_property_spec`, `reg_property_spec`, `string_property_spec`, and the add/find/set functions for each property family.
- Dependencies/integration: widely included through `hw-main.h`; encodes the simulator’s on-tree configuration ABI.
- Risks/study notes: integer/range/reg values are stored as big-endian cells, so call the typed accessors rather than reading raw arrays directly.

## `sources/binutils-gdb/sim/common/hw-tree.c`
- Purpose: parses the textual device-tree DSL, creates devices on demand, attaches properties and interrupt edges, and supports traversal/printing/lookups.
- Important symbols: `name_specifier`, split/parse helpers (`split_device_specifier`, `split_find_device`, `parse_reg_property`, `parse_ranges_property`, `parse_integer_property`, `parse_string_property`), top-level APIs `hw_tree_create`, `hw_tree_parse`, `hw_tree_finish`, `hw_tree_print`, and `hw_tree_find_*`.
- Dependencies/integration: drives `hw_create`/`hw_finish`, property setters, and `hw_port_attach`; this is the entry point behind `-o`-style simulator configuration examples in device comments.
- Risks/study notes: parsing is buffer-based and uses fixed-size arrays plus `vsprintf`, so malformed or very large inputs can overflow/abort; alias expansion comes from `/aliases`; interrupt syntax uses `>` followed by source port, destination port, and destination path.

## `sources/binutils-gdb/sim/common/hw-tree.h`
- Purpose: public API for tree creation, parsing, traversal, printing, lookup, and reset.
- Important symbols: `hw_tree_create`, `hw_tree_delete`, `hw_tree_parse`, `hw_tree_finish`, `hw_tree_traverse`, `hw_tree_find_device`, and typed property lookup helpers.
- Dependencies/integration: high-level simulator setup code can use this to build and introspect the hardware tree.
- Risks/study notes: `hw_tree_reset` is declared here but not shown in the provided implementation subset.

## `sources/binutils-gdb/sim/common/lineno.sh`
- Purpose: rewrites shell scripts on the fly so literal `$LINENO` and `$0` references become stable numeric/file values before execution.
- Important symbols/configuration: requires `<script> <tempfile> [script args]`; AWK replaces `[$]LINENO` with `NR + 1` and `"$0"` with the source filename, executes the temp file, then deletes it.
- Dependencies/integration: used by `local.mk` to run `genmloop.sh` with reliable line numbers for emitted `#line` directives.
- Risks/study notes: substitution is purely textual, so it will also rewrite literal occurrences that were not meant as shell variables.

## `sources/binutils-gdb/sim/common/local.mk`
- Purpose: Automake fragment for the shared simulator sources and generated files.
- Important symbols/configuration: common flags (`AM_CPPFLAGS`, `AM_CPPFLAGS_%C%`), archive source list `%D%/libcommon.a`, generated `version.c`, generated `hw-config.h` and `modules.c`, `SIM_COMMON_HW_OBJS`, `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, and CGEN generation macros including `CGEN_GEN_MLOOP`.
- Dependencies/integration: ties the common hardware subsystem into every enabled arch build, controls which device descriptor tables are generated, and wires the CGEN pipeline and module autodetection.
- Risks/study notes: module detection is source-text based (`sed` over `sim_install_*` names), so naming conventions matter; `hw-config.h` generation is intentionally simplistic and driven by make variables; this file is the build-time map for where many of the common sources enter per-arch simulator binaries.

## `sources/binutils-gdb/sim/common/nrun.c`
- Purpose: standalone simulator runner frontend that opens a simulator, loads a program, creates an inferior, resumes execution, and reports exit/stop status.
- Important symbols: global `sd`, signal handler `cntrl_c`, main flow through `sim_open`, `sim_load`, `sim_create_inferior`, `sim_resume`, `sim_stop_reason`, `sim_info`, and `sim_close`.
- Dependencies/integration: depends on BFD for program loading, simulator callback infrastructure, environment handling, and simulator signal translation.
- Risks/study notes: the single-step mode detection is buggy as written because `strcmp (myname - 4, "step")` subtracts 4 from the pointer instead of indexing to the filename suffix; control-C behavior differs between step and run modes, and return value semantics intentionally pass through either program exit code or terminating signal number.

## `sources/binutils-gdb/sim/common/portability.c`
- Purpose: supplies fallback implementations for uid/gid-related libc calls when the host system lacks them.
- Important symbols: stub definitions for `getegid`, `geteuid`, `getgid`, `getuid`, `setgid`, and `setuid` under corresponding `#ifndef HAVE_*`.
- Dependencies/integration: paired with `portability.h`; lets simulator code compile on constrained hosts.
- Risks/study notes: the semantics are intentionally lossy (`get*` return `0`, `set*` return `-1`), so callers must tolerate missing privilege APIs.

## `sources/binutils-gdb/sim/common/portability.h`
- Purpose: declares the fallback uid/gid prototypes when configure did not find the system declarations.
- Important symbols: conditional prototypes for the same six functions implemented in `portability.c`.
- Dependencies/integration: included where portability shims are needed.
- Risks/study notes: only meaningful on hosts missing these APIs; otherwise the system headers win.

## `sources/binutils-gdb/sim/common/sim-abort.c`
- Purpose: provides a simple `sim_engine_abort` implementation for simulators not yet using the longjmp-based engine framework.
- Important symbols: `sim_engine_abort` checks `SIM_DESC`, prints via `sim_io_evprintf`, then forces termination with `sim_io_error`; if no simulator is available, it prints to `stderr` and calls `abort()`.
- Dependencies/integration: depends on `sim-main.h`, simulator assertions, and simulator I/O; this is a bridge implementation for “old” sims that use common core pieces but not full `sim-engine`.
- Risks/study notes: it is intentionally non-recoverable and bypasses finer-grained engine error unwinding, so any caller should treat it as fatal.
