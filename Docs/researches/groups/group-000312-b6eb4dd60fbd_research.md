## `sources/binutils-gdb/gdb/gdbtypes.h`
- Purpose: central internal type-system definition for GDB. It models language types, qualifiers, layout, RTTI/C++ metadata, dynamic DWARF-driven properties, and built-in ABI types in a single shared representation.
- Important symbols/configuration: `enum type_code`; instance qualifier flags (`TYPE_INSTANCE_FLAG_*`, `TYPE_CONST`, `TYPE_VOLATILE`, address-space flags); DWARF variant support (`discriminant_range`, `variant`, `variant_part`); dynamic typing machinery (`dynamic_prop`, `dynamic_prop_list`, `dynamic_prop_node_kind`); storage/layout nodes (`field`, `range_bounds`, `type_specific`, `main_type`, `type`); C++/Ada/fixed-point payloads (`cplus_struct_type`, `gnat_aux_type`, `func_type`, `fixed_point_type_info`); built-in arch/objfile type table (`builtin_type`); allocation/construction helpers (`type_allocator`, `TYPE_ALLOC`, `init_*`, `create_*`, `lookup_*`, `resolve_dynamic_type`).
- Dependencies: pulls in `dwarf2.h` and `dwarf2_property_baton` types for dynamic properties, `gmp-utils.h` for fixed-point scaling (`gdb_mpq`), `array-view`, `enum-flags`, obstacks, unordered maps, plus many forward-declared GDB core types (`objfile`, `gdbarch`, `language_defn`, `value`, `frame_info_ptr`).
- Integration role: this header is a hub for symbol readers, expression evaluation, value printing, overload resolution, C++ ABI logic, dynamic type resolution, and target/architecture-specific built-in types. `type` instances bridge debug info, runtime layout, and language semantics.
- Risks: space-optimized unions and bitfields require correct discriminants (`type_specific_field`, `field_loc_kind`, `dynamic_prop_kind`); ownership/allocation must match `objfile` vs `gdbarch`; variant rings and typedef qualification rules are subtle; many macros bypass encapsulation and assume valid `main_type` sharing; dynamic properties can leave types partially resolved.
- Study notes: trace `type` vs `main_type` sharing first, then dynamic props and variant parts, then C++-specific macros (`TYPE_CPLUS_SPECIFIC`, `TYPE_FN_FIELD_*`), then factory/resolution functions (`create_*`, `resolve_dynamic_type`, `check_typedef`). Fixed-point support is threaded through `fixed_point_type_info` and `gmp-utils`.

## `sources/binutils-gdb/gdb/glibc-tdep.c`
- Purpose: glibc-specific helper for skipping the dynamic linker’s PLT resolver trampoline during inferior execution.
- Important symbols/configuration: `glibc_skip_solib_resolver` looks up `_dl_runtime_resolve`, then `_dl_fixup` or legacy `fixup` in the same objfile, and if `pc` is at fixup entry returns `frame_unwind_caller_pc (get_current_frame ())` as the temporary breakpoint target.
- Dependencies: `frame.h`, symbol/minsym lookup (`symtab.h`, `symfile.h`, `objfiles.h`), and the public declaration in `glibc-tdep.h`.
- Integration role: used by infrun/solib stepping logic to hide one-time lazy binding internals from the user and continue at the real call return boundary.
- Risks: symbol-name heuristic is version-sensitive and glibc-specific; if linker internals rename again or differ per platform, skipping fails silently and GDB will stop inside resolver code.
- Study notes: pair this with `SKIP_SOLIB_RESOLVER` comments in `infrun.c`; note the code deliberately treats old and new glibc resolver symbol names.

## `sources/binutils-gdb/gdb/glibc-tdep.h`
- Purpose: tiny interface header exposing the glibc resolver-skip hook.
- Important symbols/configuration: forward declaration of `struct gdbarch`; `extern CORE_ADDR glibc_skip_solib_resolver (struct gdbarch *, CORE_ADDR);`.
- Dependencies: relies on `CORE_ADDR`/`gdbarch` definitions from surrounding GDB headers included by users.
- Integration role: decouples generic infrun/arch code from the glibc-specific implementation unit.
- Risks: minimal here; behavior contract is entirely semantic and lives in the `.c` file.
- Study notes: use as the entry point when tracing where shared-library lazy-binding stepping is specialized.

## `sources/binutils-gdb/gdb/gmp-utils.c`
- Purpose: implementation of GDB’s GMP convenience layer for arbitrary-precision integers/rationals/fixed-point values.
- Important symbols/configuration: `gmp_string_printf`; `gdb_mpz::read` and `export_bits` for endian-aware signed/unsigned import/export; `gdb_mpq::get_rounded`, `read_fixed_point`, `write_fixed_point`; GMP allocator hooks `xrealloc_for_gmp`, `xfree_for_gmp`; `INIT_GDB_FILE (gmp_utils)` installs GDB memory functions into GMP.
- Dependencies: `gmp-utils.h`, GMP APIs (`mpz_*`, `mpq_*`, `mp_set_memory_functions`), GDB allocation/error helpers (`xmalloc`, `xrealloc`, `xfree`, `error`, `_()`), `array_view`, endian enums.
- Integration role: backs exact numeric conversion paths used by fixed-point types and any code needing big integer/rational semantics without leaking raw GMP state management across GDB.
- Risks: sign handling is manual because GMP import/export is unsigned-oriented; `safe` export throws on overflow while non-safe truncates; endian/bit-width mismatches can silently change values in truncate mode; allocator hook changes GMP global behavior process-wide.
- Study notes: the most ABI-relevant logic is `read`/`export_bits` and fixed-point scaling. The zero-value special cases avoid GMP no-op behavior pitfalls.

## `sources/binutils-gdb/gdb/gmp-utils.h`
- Purpose: RAII C++ wrappers around GMP integer/rational/float types adapted to GDB conventions.
- Important symbols/configuration: `gmp_string_printf`; `gdb_mpz` with constructors, integral template import/export, arithmetic/bitwise ops, `read`, `write`, `truncate`, `mask`, `pow`; `gdb_mpq` with exact rational ops and fixed-point conversion helpers; `gdb_mpf` as a thin floating wrapper; templates `gdb_mpz::set`, `as_integer`, `as_integer_truncate`.
- Dependencies: `<gmp.h>`, `<stdio.h>`, `<stdarg.h>`, `gdbsupport/traits.h`, `gdb::array_view`, GDB byte/endian types from including context.
- Integration role: provides a safe, copyable interface for exact arithmetic in type/value code, especially fixed-point and large integer paths, without exposing raw `mpz_t`/`mpq_t` lifetimes everywhere.
- Risks: template conversions depend on native object representation and explicit sign correction; `gdb_mpf` is intentionally limited compared with MPFR; operators are convenient but can obscure expensive big-number copies.
- Study notes: start with `gdb_mpz::read/write/export_bits`; then `gdb_mpq::read_fixed_point/write_fixed_point`; note that `gdbtypes.h` uses `gdb_mpq` in `fixed_point_type_info`.

## `sources/binutils-gdb/gdb/gnu-nat-mig.h`
- Purpose: declarations for Mach Interface Generator server entry points used by the GNU/Hurd native target.
- Important symbols/configuration: `exc_server`, `msg_reply_server`, `notify_server`, `process_reply_server`.
- Dependencies: Mach message headers (`<mach/boolean.h>`, `<mach/message.h>`).
- Integration role: lets `gnu-nat.c` dispatch received Mach messages through generated MIG server demultiplexers.
- Risks: interface must match generated MIG stubs exactly; any signature drift breaks message handling at runtime.
- Study notes: this file is only the bridge; the real behavior is in MIG-generated `_S.h`/`_U.h` stubs plus handler functions implemented in `gnu-nat.c`.

## `sources/binutils-gdb/gdb/gnu-nat.c`
- Purpose: native target backend for GNU/Hurd/Mach. It manages inferior tasks/threads, exception ports, suspend counts, signal delivery, wait/event handling, memory transfer, and Hurd-specific CLI controls.
- Important symbols/configuration: global target state (`gnu_target`, `gnu_current_inf`, `proc_server`, `waiting_inf`, `proc_wait_pid`, `proc_waits_pending`, `gnu_debug_flag`); per-inferior state `struct inf`; RPC macros `INF_MSGPORT_RPC` / `INF_RESUME_MSGPORT_RPC`; lifecycle/scheduling methods (`inf_startup`, `inf_attach`, `inf_detach`, `inf_resume`, `inf_suspend`, `inf_update_suspends`, `inf_validate_procs`); thread/task helpers (`make_proc`, `proc_update_sc`, `proc_abort`, `proc_get_state`, exception-port steal/restore, `proc_trace`); event path (`wait`, `S_exception_raise_request`, `do_mach_notify_dead_name`, `S_proc_wait_reply`, `S_msg_sig_post_untraced_reply`); memory/AUXV transport (`gnu_read_inferior`, `gnu_write_inferior`, `gnu_xfer_memory`, `gnu_xfer_auxv`); command registration in `INIT_GDB_FILE (gnu_nat)`.
- Dependencies: extensive Mach/Hurd C APIs and MIG stubs, ptrace/fork-inferior support, GDB target/inferior/thread/core headers, `portinfo.h`, ELF auxv types, target terminal and CLI registration helpers.
- Integration role: concrete implementation of `target_ops` for Hurd, translating GDB operations into Mach task/thread RPCs. It also exposes maintenance/user commands for suspend-count, exception-port, signal-thread, and port-right inspection.
- Risks: heavy reliance on global singleton state and one outstanding proc wait; suspend-count bookkeeping is delicate and split across task/thread layers; exception-port stealing/restoration can interfere with external handlers; signal-thread selection is heuristic (`second thread` assumption); memory writes temporarily change region protections and assume mappings stay stable; message handling and thread discovery are race-prone when the inferior runs.
- Study notes: read in this order: `struct inf` state model, `proc_update_sc`/resume-suspend logic, `wait` plus MIG callback handlers, attach/create-inferior flow, then memory transfer helpers. The CLI half is secondary but shows the intended operational knobs for this backend.

## `sources/binutils-gdb/gdb/gnu-nat.h`
- Purpose: public/internal header for the GNU/Hurd native target, defining thread/task records and the `gnu_nat_target` target class.
- Important symbols/configuration: Mach `thread_info` name workaround; global `gnu_current_inf`; `struct proc` with ports, suspend counts, cached thread state, exception-port bookkeeping, and fetched-register tracking; helper APIs `inf_tid_to_thread`, `inf_threads`, `inf_update_procs`, `proc_string`; debug macros `proc_debug` and `debug`; `struct gnu_nat_target : public inf_child_target` with overridden target methods and Hurd-specific helpers.
- Dependencies: Mach headers, `inf-child.h`, GDB thread/target base types.
- Integration role: declares the concrete target interface consumed by the rest of GDB and separates reusable proc/thread declarations from the large implementation file.
- Risks: `struct proc` exposes mutable low-level state broadly; correctness depends on external code respecting suspend-count, exception-port, and cache invariants. The `find_memory_regions` declaration includes a `void *data` parameter while the implementation shown only takes `func`, which is worth checking against the actual base signature.
- Study notes: use this as the map for `gnu-nat.c`; `proc` fields (`sc`, `cur_sc`, `run_sc`, `pause_sc`, `resume_sc`, `detach_sc`) are the key to understanding scheduling behavior.

## `sources/binutils-gdb/gdb/gnu-v2-abi.c`
- Purpose: implements GDB C++ ABI hooks for the legacy GNU G++ v2 ABI.
- Important symbols/configuration: ABI name recognizers (`gnuv2_is_destructor_name`, `gnuv2_is_constructor_name`, `gnuv2_is_vtable_name`, `gnuv2_is_operator_name`); virtual dispatch recovery (`gnuv2_virtual_fn_field`); RTTI lookup (`gnuv2_value_rtti_type`); virtual-base matching and offset computation (`vb_match`, `gnuv2_baseclass_offset`); `init_gnuv2_ops` fills `cp_abi_ops`, and `INIT_GDB_FILE (gnu_v2_abi)` registers it.
- Dependencies: symbols/types/values (`symtab.h`, `gdbtypes.h`, `value.h`), demangling (`demangle.h`, `gdb-demangle.h`), and C++ ABI support interfaces (`cp-abi.h`, `cp-support.h`).
- Integration role: plugs into GDB’s C++ ABI abstraction so expression evaluation, RTTI-based dynamic typing, virtual call resolution, and base-class offset calculation work for binaries built with the older GNU ABI.
- Risks: many decisions are naming/layout heuristics tied to old g++ output; vtable interpretation is partly hard-coded; fallback handling for old compilers and multiple inheritance is explicitly imperfect; RTTI lookup depends on minimal symbols and demangling succeeding.
- Study notes: study `gnuv2_virtual_fn_field` alongside `TYPE_FN_FIELD_*`, `TYPE_VPTR_*`, and `get_vptr_fieldno`; then read `gnuv2_value_rtti_type` for how runtime type recovery piggybacks on vtable symbol names.
