## `sources/binutils-gdb/gdb/varobj.c`
- Purpose: implements GDB/MI variable objects end to end: creation, lookup, child enumeration, updates, formatting, mutability, Python pretty-printer integration, lifetime management, and invalidation on objfile unload.
- Core state: `varobj_root` binds a root expression to language, arch, scope block, frame/thread identity, floating/global flags, and root lang callbacks; `varobj_dynamic` tracks Python visualizer state, child iterator, and the extra prefetched child used for `has_more`; globals `rootlist` and `varobj_table` are the live registries.
- Key flows: `varobj_create` parses/evaluates the expression in a selected/specified frame, caches type/value/lang ops, and optionally installs the object; `varobj_update` walks the tree, reevaluates root/children, detects value/type changes, updates dynamic children, and reports `varobj_update_result`; `install_new_value` is the central state transition for fetch/lazy handling, textual comparison, pretty-printer installation, and `not_fetched`/`updated` bookkeeping.
- Dependencies/integration: heavily coupled to expression parsing/evaluation (`parse_exp_1`, `value::evaluate`), frame/thread selection, language-specific `lang_varobj_ops`, value printing, observer hooks, and optional Python APIs (`gdbpy_*`, `py_varobj_get_iterator`). `INIT_GDB_FILE(varobj)` registers debug settings and an `free_objfile` observer for invalidation.
- Risks: root evaluation temporarily changes selected frame/thread; floating varobjs can replace the whole root object on type changes; update logic relies on textual value comparison, so printer changes affect change detection; dynamic-child support is intentionally partial for path expressions and tolerant of non-conforming pretty-printers by skipping them.
- Study notes: follow `varobj_create` -> `install_new_value` -> `varobj_list_children` -> `varobj_update`; mutation handling is split between RTTI-driven `update_type_if_necessary` and language hook `value_has_mutated`; objfile teardown safety is enforced by `varobj_invalidate_if_uses_objfile`.

## `sources/binutils-gdb/gdb/varobj.h`
- Purpose: public interface and data model for GDB variable objects.
- Important types: `varobj_display_formats`, `varobj_type`, `varobj_scope_status`, `varobj_update_result`, and `varobj` itself. `varobj` stores expression/name/path, object name, type/value, child vector, root pointer, display format, frozen/update flags, requested child range, and dynamic extension pointer.
- Language abstraction: `lang_varobj_ops` defines the per-language contract for child count/naming, path expression synthesis, child value/type lookup, textual formatting, changeability, mutation detection, and path-expression suitability. Visible backends are `c_varobj_ops`, `cplus_varobj_ops`, and `ada_varobj_ops`.
- API surface: creation/deletion, lookup, formatting/value access, child listing and range control, updating, editability, visualizer control, type/path helpers, and utility functions like `all_root_varobjs` and `varobj_restrict_range`.
- Integration role: this header is the bridge between MI/front-end varobj operations, language-specific implementations, and the core implementation in `varobj.c`.
- Risks/study notes: invariants matter more than the structure suggests, especially “changeable values are either null or non-lazy” and fake-child detection via `CPLUS_FAKE_CHILD`; `newobj` in `varobj_update_result` is ownership-sensitive and documented as caller-freed.

## `sources/binutils-gdb/gdb/vax-bsd-nat.c`
- Purpose: native NetBSD/OpenBSD-style VAX target support for live ptrace debugging plus kernel VM PCB register extraction.
- Main symbols: `vax_bsd_nat_target` overrides `fetch_registers`/`store_registers`; `vaxbsd_supply_gregset` and `vaxbsd_collect_gregset` translate raw `struct reg` storage to GDB regcache layout; `vaxbsd_supply_pcb` populates registers from a kernel `struct pcb`.
- Dependencies: OS headers (`sys/ptrace.h`, `machine/reg.h`, `machine/pcb.h`), generic native layers (`inf-ptrace.h`, `netbsd-nat.h`), VAX register numbering from `vax-tdep.h`, and kernel-VM support in `bsd-kvm.h`.
- Integration role: plugs a concrete native target instance into GDB via `add_inf_child_target`, and separately registers PCB decoding for kernel-image debugging with `bsd_kvm_add_target`.
- Risks: `vaxbsd_collect_gregset` iterates `i <= VAX_NUM_REGS`, unlike the supply loop’s `< VAX_NUM_REGS`; if `struct reg` only has 17 register slots this is an off-by-one write/read hazard, otherwise it reflects an ABI detail not visible here.
- Study notes: compare register ordering here with `vax-tdep.c`’s `vax_supply_gregset` and `VAX_NUM_REGS` in the header to verify whether the `<=` loop is intentional.

## `sources/binutils-gdb/gdb/vax-netbsd-tdep.c`
- Purpose: OS ABI glue for NetBSD/VAX ELF.
- Main logic: `vaxnbsd_elf_init_abi` first applies generic NetBSD ABI setup with `nbsd_init_abi`, then installs SVR4 shared-library operations through `set_solib_svr4_ops(..., make_svr4_ilp32_solib_ops)`.
- Dependencies: `osabi.h`, `arch-utils.h`, generic NetBSD target code, VAX target definitions, and SVR4 solib handling.
- Integration role: `INIT_GDB_FILE(vaxnbsd_tdep)` registers the initializer for `(bfd_arch_vax, GDB_OSABI_NETBSD)`, so `vax_gdbarch_init` can apply these overrides through `gdbarch_init_osabi`.
- Risks: minimal file, but behavior depends entirely on external ABI hooks; if NetBSD/VAX diverges from generic ILP32 SVR4 shared library assumptions, this is where the mismatch enters.
- Study notes: read together with `vax-tdep.c` to separate generic VAX mechanics from NetBSD-specific ELF/solib policy.

## `sources/binutils-gdb/gdb/vax-tdep.c`
- Purpose: generic VAX architecture backend: register naming/types, core-regset decoding, calling convention, return values, breakpoint encoding, prologue skipping, frame unwinding/base computation, and `gdbarch` initialization.
- Important symbols/configuration: `vax_register_name`, `vax_register_type`, `vax_gregset`, `vax_store_arguments`, `vax_push_dummy_call`, `vax_return_value`, `vax_break_insn`, `vax_skip_prologue`, `vax_frame_cache`, `vax_frame_unwind`, `vax_frame_base`, `vax_frame_num_args`, and `vax_gdbarch_init`.
- ABI behavior: arguments are stack-built and pointed to by `AP`; struct returns use `R1` for the destination pointer on calls and `R0` to return the address from callees; scalar return values use `R0` and optionally `R1`; breakpoint opcode is single byte `0x03`.
- Unwinding/frame logic: frame base is `FP`; saved-register locations are reconstructed from the saved mask/control word at `FP+4`; PC/FP/AP/PS are always materialized from fixed offsets; saved SP is synthesized from post-save-stack position plus low control bits.
- Dependencies/integration: depends on generic frame/regcache/value/gdbarch infrastructure and on `vax-tdep.h` register numbering; `INIT_GDB_FILE(vax_tdep)` registers the architecture, and `gdbarch_init_osabi` later lets OS-specific code like `vax-netbsd-tdep.c` specialize it.
- Risks: prologue skipping is opcode-pattern based and narrow; frame unwinding assumes documented CALLS/CALLG frame layouts; register type is always `builtin_int`, which is simple but may hide nuances for PS/PC semantics.
- Study notes: good entry points are `vax_push_dummy_call` for inferior function calls and `vax_frame_cache` for unwind semantics; cross-check `VAX_NUM_REGS` and register order against native/core register suppliers.

## `sources/binutils-gdb/gdb/vax-tdep.h`
- Purpose: VAX architectural constants shared by target-dependent/native code.
- Content: defines `enum vax_regnum` for key register numbers (`R0`, `R1`, `AP=12`, `FP`, `SP`, `PC`, `PS`) and `#define VAX_NUM_REGS 17`.
- Integration role: establishes the register numbering contract used by regcache population, unwinding, ABI return logic, and native ptrace/PCB code.
- Risks: tiny but ABI-critical; any mismatch with actual OS register layouts would corrupt register transfer everywhere.
- Study notes: use this as the authoritative index map when reading VAX register loops in both `vax-tdep.c` and `vax-bsd-nat.c`.

## `sources/binutils-gdb/gdb/version.in`
- Purpose: source template for the GDB version string.
- Content: `18.0.50.DATE-git`, implying a development snapshot placeholder rather than a final release tag.
- Integration role: consumed by build/version-generation machinery outside the visible subset to stamp binaries/docs.
- Risks: no logic here; the only caution is that downstream packaging/build scripts must replace or preserve the `DATE-git` convention consistently.
- Study notes: treat this as build metadata, not runtime code.

## `sources/binutils-gdb/gdb/windows-nat.c`
- Purpose: full native Windows process-debugging backend for GDB, including attach/create, wait/resume, non-stop/all-stop event handling, thread lifecycle, DLL tracking, memory/register access, detach/kill, Cygwin-specific signal interception, and command/runtime configuration.
- Core architecture: `windows_nat_target` runs a dedicated `process_thread` because some Win32 debug APIs must be called from the attaching/creating thread; the main thread communicates through `m_queue`, `m_pushed_event`, `m_response_event`, and `m_wait_event`. `m_last_debug_event`, `m_debug_event_pending`, and `m_continued` coordinate event ownership between the worker and the GDB core.
- Key flows: `attach`/`create_inferior` initialize process state, then `do_initial_windows_stuff` consumes startup events up to the initial breakpoint; `wait` loops over `get_windows_debug_event`, handling pending synthetic stops and translating Win32 debug events to `target_waitstatus`; `resume` uses `prepare_resume` plus `windows_continue`; `detach` flushes `DBG_REPLY_LATER` events before `DebugActiveProcessStop`.
- Important configuration and commands: booleans `debug_exec`, `debug_events`, `debug_memory`, `debug_exceptions`, `new_console`, `new_group`, `useshell`, and `cygwin_exceptions`; `signal-event` CLI command supports Windows JIT-debugger handoff.
- Dependencies/integration: deep coupling with Win32 debug APIs (`WaitForDebugEvent`, `ContinueDebugEvent`, `DebugActiveProcess`, `CreateProcess`, `SuspendThread`, `Read/WriteProcessMemory`, etc.), GDB inferior/thread/target layers, nat/windows shared code, DLL/xml machinery, and Cygwin conversion/runtime APIs under `__CYGWIN__`.
- Risks: this file is concurrency- and state-machine-heavy. The most fragile areas are `DBG_REPLY_LATER` bookkeeping, detach while events are in flight, suspended-thread pending events, and Cygwin signal-thread coordination. There are also platform splits for WOW64, shell launching, and manual command-line redirection emulation on non-Cygwin Windows.
- Study notes: the large file header comment is essential design documentation. Read in this order: intro comment, `process_thread`/`do_synchronously`, `get_windows_debug_event`, `wait`, `windows_continue`/`prepare_resume`, then `detach`. For startup and process creation, compare Cygwin and non-Cygwin branches in `create_inferior`.

## `sources/binutils-gdb/gdb/windows-nat.h`
- Purpose: interface and shared data structures for the Windows native target implementation.
- Main types: `windows_solib`, `windows_continue_flag`/`windows_continue_flags`, `windows_private_thread_info`, `windows_per_inferior`, and abstract `windows_nat_target`.
- Important contracts: `windows_per_inferior` extends shared nat/windows process state with DLL tracking, arch register mappings, initialization flags, WOW64/Cygwin fields, and overridable handlers for debug strings, DLL load/unload, and access violations. `windows_nat_target` declares the full target_ops surface plus protected arch-specific hooks for register/context/breakpoint handling.
- Integration role: splits common event/process orchestration from per-architecture register logic. Concrete architecture backends must implement `initialize_windows_arch`, context stepping/continue, register fetch/store, and breakpoint classification.
- Helper infrastructure: debug-print macros, `as_windows_thread_info`, and the `all_windows_threads` iterator/range adapter expose nat-layer thread objects in GDB-native loops.
- Risks: correctness depends on the hidden shared `windows_thread_info` semantics from `nat/windows-nat.h`; multiple inheritance in `windows_private_thread_info` is intentional but nontrivial; comment on replacing the iterator with C++20 ranges shows this is compatibility-driven code.
- Study notes: use this header to understand ownership boundaries before reading `windows-nat.c`; especially note which methods are generic control-plane logic versus architecture-specific overrides.
