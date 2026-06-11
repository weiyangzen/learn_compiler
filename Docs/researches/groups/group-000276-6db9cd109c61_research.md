## `sources/binutils-gdb/gdb/ada-lang.h`
Purpose: central Ada-language interface for GDB. It exposes parser, symbol lookup, type/value decoding, printing, overload resolution, exception catchpoints, and tasking APIs used across the Ada support files.

Important symbols/configuration:
- `ADA_KNOWN_RUNTIME_FILE_NAME_PATTERNS` and `ADA_KNOWN_AUXILIARY_FUNCTION_NAME_PATTERNS` hard-code regex filters for runtime files and compiler-generated functions.
- Safety limits: `MAX_ENCLOSING_FRAME_LEVELS` and `MAX_RENAMING_CHAIN_LENGTH`.
- Core enums/structs: `ada_renaming_category`, `ada_exception_catchpoint_kind`, `ada_task_info`, `ada_exc_info`, `ada_opname_map`.

Dependencies/integration:
- Pulls in `value.h`, `gdbtypes.h`, `breakpoint.h`; most declarations are implemented in `ada-lang.c`, `ada-typeprint.c`, `ada-tasks.c`, `ada-exp.y`.
- Defines the public contract that Ada printing, expression parsing, task listing, and symbol resolution depend on.

Risks:
- Heavy reliance on GNAT naming/layout conventions (`ada_decode`, `ada_encode`, parallel types, variant helpers); mismatched debug info can break many callers.
- Runtime file/function filters are compile-time macros, not configurable.
- Several APIs assume target/runtime cooperation, especially task PTID computation and exception/task metadata.

Study notes:
- Read this as the Ada support map: arrays/descriptors, variants/tagged types, symbol decoding, tasking, and catchpoints are the main subsystems.
- The header separates “decoded view” helpers from raw GDB `type`/`value` handling; that distinction matters in the implementation files.

## `sources/binutils-gdb/gdb/ada-tasks.c`
Purpose: implements Ada task inspection and task-oriented commands (`info tasks`, `task`, `task apply`) by reading GNAT runtime task-control-block structures from inferior memory.

Important symbols/configuration:
- Runtime symbols: `KNOWN_TASKS_NAME` (`system__tasking__debug__known_tasks`) and `KNOWN_TASKS_LIST` (`system__tasking__debug__first_task`).
- Per-program-space cache: `ada_tasks_pspace_data` stores TCB types/field numbers and CPU offset.
- Per-inferior cache: `ada_tasks_inferior_data` stores task-list source kind, location, and current `task_list`.
- `ada_get_tcb_types_info` discovers GNAT runtime type/field layouts dynamically from debug info.

Dependencies/integration:
- Uses Ada helpers from `ada-lang.h` for field lookup, array coercion, variant/static-record fixing, PTID lookup, and printable-frame selection.
- Integrates with GDB observer system (`normal_stop`, `new_objfile`, `all_objfiles_removed`) to invalidate caches when execution or symbol state changes.
- Uses target hook `target_get_ada_task_ptid` to map Ada runtime thread fields to GDB `ptid_t`.

Risks:
- Strong coupling to GNAT runtime symbol names and field names; stripped or layout-changed runtimes fall back only partially.
- Some field lookups are optional and produce degraded output rather than hard failure, which can hide partial incompatibilities.
- `read_fat_string_value` caches field numbers in function statics, assuming stable fat-string layout during process lifetime.
- Linked-list traversal has no explicit cycle guard; it trusts runtime integrity.

Study notes:
- The core flow is: detect task list format -> discover TCB type layout -> read ATCBs -> synthesize `ada_task_info` -> expose via CLI/MI.
- Command-layer code is mostly thin wrappers around the cached task list; cache invalidation is critical to correctness.

## `sources/binutils-gdb/gdb/ada-typeprint.c`
Purpose: Ada-specific pretty-printer for types, translating GNAT/GDB internal type representations into Ada-like syntax for `ptype` and related output.

Important symbols/configuration:
- `decoded_type_name` converts encoded GNAT names (`__` separators, `___` suffixes) into printable Ada names.
- Range printers: `print_range`, `print_range_type`, `print_dynamic_range_bound`.
- Structural printers: `print_array_type`, `print_record_type`, `print_unchecked_union_type`, `print_func_type`.
- Variant support handles both older field-name encodings and newer dynamic `DYN_PROP_VARIANT_PARTS`.

Dependencies/integration:
- Depends heavily on Ada helper APIs from `ada-lang.h`: type decoding, discrete bounds, modular types, variant metadata, array descriptor coercion, tagged/parent type queries.
- Falls back to `c_print_type` for some unsupported/internal cases.
- Consumed via `ada_print_type` / `ada_print_typedef` language hooks.

Risks:
- Large amount of logic depends on naming encodings like `___XD`, `___XA`, `___XVE`, `___XVU`; malformed or incomplete debug info degrades output.
- `decoded_type_name` uses a process-global static buffer, so it is not reentrant/thread-safe.
- Dynamic range/variant printing sometimes substitutes placeholders (`<>`, `?`) when runtime property evaluation is unavailable.

Study notes:
- This file is mostly about reconstructing source-level Ada syntax from compiler artifacts.
- The split between legacy variant encoding and `dynamic_prop`-based variant parts is important for understanding newer DWARF handling.

## `sources/binutils-gdb/gdb/ada-unicode.py`
Purpose: build-time generator for `ada-casefold.h`, producing compact Unicode case-folding ranges for Ada name handling.

Important symbols/configuration:
- `Range` stores `[start, end]` plus upper/lower deltas.
- `process_codepoint` groups contiguous code points with identical case-fold deltas.
- Skips multi-character folds and uncased points; explicitly calls out `U+00DF`/eszett as unsupported by the simple delta scheme.

Dependencies/integration:
- Uses Python `str.lower`/`str.upper` as the Unicode data source.
- Uses `gdbcopyright` to emit a standard GDB header comment.
- Output is plain table entries intended for a generated header, not a standalone artifact.

Risks:
- Iterates `range(0, 0x10FFFF)`, which excludes `0x10FFFF` itself.
- Correctness depends on the host Python Unicode database version; generated tables can vary across Python versions if Unicode data changes.
- Multi-character folds are intentionally unsupported, so full Unicode case-folding semantics are not represented.

Study notes:
- The generator optimizes for simple run-length-style delta compression, not complete Unicode folding fidelity.
- If Ada identifier matching bugs arise around non-ASCII case behavior, this script is part of the pipeline to inspect.

## `sources/binutils-gdb/gdb/ada-valprint.c`
Purpose: Ada-specific value printer, formatting runtime values in Ada syntax rather than default C-style GDB output.

Important symbols/configuration:
- Scalar/number printing: `ada_print_scalar`, `ada_value_print_num`, `ada_val_print_enum`, `ada_print_floating`.
- Composite printers: `ada_value_print_array`, `ada_val_print_struct_union`, packed-array helper `val_print_packed_array_elements`.
- Reference/pointer logic: `ada_value_print_ptr`, `ada_val_print_ref`.
- Entry points: `ada_value_print_inner` and `ada_value_print`.

Dependencies/integration:
- Leans on Ada decode/fixup helpers: array descriptors, packed arrays, tagged types, dynamic type resolution, variant selection, aligned values.
- Uses generic GDB printing infrastructure (`common_val_print`, `value_print_array_elements`, annotations, styles).
- Complements `ada-typeprint.c`: one prints types, this prints values.

Risks:
- Many special cases exist for GNAT encodings (`System.Address` as int, tagged types at base address, array descriptors, packed bitfields).
- Some formatting decisions are Ada-specific but layered over generic GDB printing; mismatched type normalization can produce confusing output.
- `ada_print_floating` rewrites generic float strings heuristically, so unusual backend formats may not normalize perfectly.

Study notes:
- The first major split is decoded/dynamic Ada view vs raw GDB `value`.
- Packed arrays, fat pointers, references, and tagged records are the high-complexity paths worth tracing first.

## `sources/binutils-gdb/gdb/ada-varobj.c`
Purpose: Ada-specific varobj adapter for MI/frontends, teaching GDB how to enumerate children, names, paths, and mutation behavior for Ada values.

Important symbols/configuration:
- Core normalization helpers: `ada_varobj_decode_var` and `ada_varobj_adjust_for_child_access`.
- Child discovery/description: `ada_varobj_get_number_of_children`, `ada_varobj_describe_child`, plus struct/array/pointer-specialized helpers.
- `ada_varobj_ops` installs the Ada callbacks used by the varobj subsystem.

Dependencies/integration:
- Uses Ada decode/value helpers extensively for arrays, tagged types, unconstrained-array access types, and scalar rendering.
- Integrates with generic varobj formatting and change-detection logic through `lang_varobj_ops`.

Risks:
- Code must support `(value,type)` pairs where `value` may be null; many branches exist solely to avoid dereferencing absent runtime values.
- Wrapper fields and tagged types require careful recursion control; comments note infinite-loop hazards if the wrong helper is used.
- Variant parts are intentionally hidden when the record has not been “fixed” to an active branch, so null-pointer or out-of-scope cases can under-report structure.

Study notes:
- This file is mostly about turning Ada-specific layout quirks into stable frontend tree nodes.
- Path-expression generation for enum-indexed arrays is subtle because Ada literals may require type qualification to disambiguate.

## `sources/binutils-gdb/gdb/addrmap.c`
Purpose: implementation of a transition-based address map used to associate address ranges with GDB objects efficiently.

Important symbols/configuration:
- Two representations:
  - `addrmap_fixed`: sorted transition array, fast lookup/compact storage.
  - `addrmap_mutable`: splay-tree-backed editable map.
- `set_empty` is the key mutation primitive: it only fills previously unmapped (`NULL`) regions.
- `addrmap_dump` prints transition boundaries, with optional filtering and annotation.

Dependencies/integration:
- Uses `splay-tree.h`, `gdb_obstack`, `function_view`, selftest infrastructure.
- `addrmap_fixed` is constructed from a mutable map and stored on an obstack.

Risks:
- Mutable keys are heap-allocated `CORE_ADDR*` wrappers because `splay_tree_key` may not match address size; this is easy to overlook.
- `set_empty` uses inclusive end addresses and has explicit `CORE_ADDR_MAX` handling, which is unusual but deliberate.
- Comments in `addrmap.h` mention leaking deleted node keys until container teardown; here `splay_tree_delete` frees surviving keys via `xfree_wrapper`, but deletion behavior depends on splay-tree library semantics.

Study notes:
- The data model is “transition points”, not explicit intervals.
- Binary search in `addrmap_fixed::do_find` is written carefully to keep the midpoint rounded upward so two-element ranges converge correctly.

## `sources/binutils-gdb/gdb/addrmap.h`
Purpose: public interface for the fixed and mutable address-map abstractions.

Important symbols/configuration:
- `addrmap` base class exposes `find` and `foreach`.
- `addrmap_fixed` stores a sorted array of `addrmap_transition`.
- `addrmap_mutable` exposes `set_empty` and `clear`; move-only, non-copyable.
- `addrmap_dump` is the shared debugging/inspection utility.

Dependencies/integration:
- Depends on `function-view.h`, `gdb_obstack.h`, and `splay-tree.h`.
- Designed for mapping code addresses to internal objects like blocks, symtabs, or psymtabs.

Risks:
- The API intentionally exposes only one mutation primitive (`set_empty`), so callers must fit its “fill unassigned holes” semantics.
- Inclusive-end semantics differ from many interval APIs and are easy to misuse.
- `addrmap_fixed` ownership is obstack-based; lifetime assumptions matter.

Study notes:
- Read the long `set_empty` comment; it explains the intended lexical-block use case and why overwrite-free semantics are the core operation.
- The base class uses virtual private workers, so both const and mutable callers share one abstraction.

## `sources/binutils-gdb/gdb/agent.c`
Purpose: small control module for enabling/disabling GDB’s use of an in-inferior “agent” helper, if supported by the target.

Important symbols/configuration:
- User setting: `set/show agent`, backed by `can_use_agent` enum values `"on"`/`"off"`.
- `set_can_use_agent` toggles target state and ensures required symbols are looked up before enabling.
- `agent_new_objfile` opportunistically looks up agent symbols when new objfiles arrive.

Dependencies/integration:
- Talks to `gdbsupport/agent.h` via `agent_loaded_p`, `agent_look_up_symbols`, `target_use_agent`.
- Hooks the `new_objfile` observer and registers a standard set/show command.

Risks:
- Behavior is entirely target- and symbol-dependent; enabling can silently fall back to off if `target_use_agent` fails.
- Symbol lookup is deferred until needed, so debugging symbol availability directly affects feature activation timing.

Study notes:
- This file is policy/UI glue, not the agent implementation.
- The main thing to trace next is the target-layer contract in `gdbsupport/agent.h` and the target’s `target_use_agent` implementation.

## `sources/binutils-gdb/gdb/aix-thread.c`
Purpose: AIX pthread debugging target layer built on `libpthdebug`, plus register/memory bridging between GDB and AIX kernel/user threads.

Important symbols/configuration:
- `aix_thread_target` overrides thread-target operations: wait/resume, register fetch/store, thread list sync, memory xfer, Ada PTID mapping.
- Per-inferior state: `aix_thread_variables` tracks `pd_able`, `pd_active`, `pd_session`, stub breakpoint address, arch width, and exited threads.
- Callback table `pd_callbacks` supplies symbol lookup, memory/register access, and allocation hooks to `libpthdebug`.

Dependencies/integration:
- Integrates deeply with AIX APIs: `ptrace`, `getthrds`, `sys/pthdebug.h`, PowerPC register layouts, VMX/VSX contexts.
- Uses GDB observer hooks (`new_objfile`, `inferior_created`) to detect threaded programs and activate the target.
- Implements `get_ada_task_ptid`, which directly affects `ada-tasks.c` on AIX.

Risks:
- Complex split between kernel threads and user threads; some operations go through `ptrace`, others through `pthdb`.
- Many ptrace paths explicitly tolerate `EPERM` or partial failure and zero registers, which preserves UI behavior but can mask accuracy issues.
- Thread synchronization logic is nontrivial and tailored to `libpthdebug` quirks documented in comments.
- Architecture-specific assumptions are pervasive: PowerPC register numbering, 32/64-bit modes, VMX/VSX availability.

Study notes:
- The lifecycle is: detect pthreaded inferior -> set stub breakpoint -> initialize `pthdb` session -> sync thread lists on stops.
- Register handling dominates the file; separate mentally into user-thread context ops and kernel-thread ptrace ops.

## `sources/binutils-gdb/gdb/alloc.c`
Purpose: GDB-local definitions of `xmalloc`/`xrealloc`/`xcalloc`/`xmalloc_failed`, kept outside common libraries to avoid symbol clashes with libiberty/readline.

Important symbols/configuration:
- `xmalloc`, `xrealloc`, `xcalloc` guarantee non-NULL results or call `malloc_failure`.
- Zero-size allocations are coerced to size 1 to match libiberty semantics.

Dependencies/integration:
- Includes `libiberty.h` and `gdbsupport/errors.h`.
- Shared by both GDB and gdbserver according to the file comment.

Risks:
- This file must stay behavior-compatible with libiberty’s allocation helpers.
- The unusual placement means refactors into shared libraries can accidentally reintroduce duplicate symbol issues.

Study notes:
- Minimal code, but important build/linkage context.
- The key invariant is “never return NULL”; all callers may rely on that.

## `sources/binutils-gdb/gdb/alpha-bsd-nat.c`
Purpose: native Alpha BSD target support for register access via `ptrace`, plus BSD kernel-VM PCB support.

Important symbols/configuration:
- `alpha_bsd_nat_target` overrides `fetch_registers` and `store_registers`.
- `getregs_supplies` defines which register numbers come from `PT_GETREGS`.
- `alphabsd_supply_pcb` maps BSD kernel `pcb` state into GDB registers for kvm debugging.

Dependencies/integration:
- Uses `inf-ptrace`, `netbsd-nat`, BSD `ptrace`/`machine/reg.h`, and Alpha helpers from `alpha-bsd-tdep.*`.
- Registers itself via `add_inf_child_target` and adds kernel-VM support with `bsd_kvm_add_target`.

Risks:
- Strong OS ABI dependence: exact `struct reg`, `struct fpreg`, and `struct pcb` layouts must match the target system headers.
- Error handling is immediate `perror_with_name`, so partial register fetch/store is not tolerated.

Study notes:
- This file is mostly transport glue; actual packing/unpacking is delegated to `alpha-bsd-tdep.c`.
- The kvm PCB path is separate from live `ptrace` register access and worth keeping distinct when tracing bugs.

## `sources/binutils-gdb/gdb/alpha-bsd-tdep.c`
Purpose: Alpha BSD register marshalling helpers shared by BSD-native/core-file code.

Important symbols/configuration:
- `alphabsd_supply_reg` / `alphabsd_fill_reg` map BSD general registers to/from GDB.
- `alphabsd_supply_fpreg` / `alphabsd_fill_fpreg` do the same for floating-point registers.
- Assumes BSD register structure layout where PC and FPCR occupy fixed slots.

Dependencies/integration:
- Thin wrappers over generic Alpha helpers: `alpha_supply_int_regs`, `alpha_fill_int_regs`, `alpha_supply_fp_regs`, `alpha_fill_fp_regs`.
- Used by `alpha-bsd-nat.c` and likely by Alpha BSD core/regset code.

Risks:
- Layout assumptions are encoded in constants like “PC is at slot 32” and “FPCR is at slot 33”; ABI drift would break register mapping silently.

Study notes:
- Small but central ABI adapter.
- Best read alongside the corresponding system `struct reg`/`struct fpreg` definitions if debugging register mismatches.

## `sources/binutils-gdb/gdb/alpha-bsd-tdep.h`
Purpose: header for Alpha BSD register marshalling helpers and exported NetBSD regset iteration API.

Important symbols/configuration:
- Declares `alphabsd_supply_reg/fill_reg` and `alphabsd_supply_fpreg/fill_fpreg`.
- Declares `alphanbsd_iterate_over_regset_sections` for core-file regset section enumeration.

Dependencies/integration:
- Includes `gdbarch.h`; forward-declares `regcache`.
- Bridges native/core readers with the Alpha BSD ABI helper layer.

Risks:
- Very small API surface, but correctness depends on caller/callee agreement on buffer layout and register numbering.

Study notes:
- This header is the seam between Alpha BSD ABI logic and the consumers in native/core support code.
