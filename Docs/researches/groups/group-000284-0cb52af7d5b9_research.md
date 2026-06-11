## `sources/binutils-gdb/gdb/ax-general.c`
- Purpose: builds, disassembles, and validates GDB “agent expressions”, a bytecode stream meant to run on remote tracing agents rather than in host-side expression evaluators.
- Important symbols: `append_const`/`read_const` encode big-endian immediates; `ax_const_l`, `ax_reg`, `ax_tsv`, `ax_string`, `ax_goto`/`ax_label` are the main bytecode emitters; `aop_map` plus `ax_print` decode opcodes using `gdbsupport/ax.def`; `ax_reqs` computes stack heights, jump validity, register mask use, and `agent_flaw_*`.
- Dependencies: `ax.h` for `agent_expr` and opcode enum, `gdbarch` hooks for register mapping and pseudo-register support, GDB diagnostics/UI helpers for printing and errors.
- Integration role: this is the implementation behind tracepoint/agent bytecode generation and sanity checking; `ax_reqs` is effectively the verifier for bytecode structural correctness.
- Risks: `ax_pick` calls `append_const (x, 1, depth)`, which appears argument-swapped relative to the helper signature and would emit malformed operands; `ax_label` patches without explicit bounds checking on `patch`; floating-point constants are explicitly unsupported.
- Study notes: `ax_reqs` is the best entry point for understanding the bytecode model because it encodes stack discipline, branch rules, and register tracking in one pass.

## `sources/binutils-gdb/gdb/ax.h`
- Purpose: declares the agent-expression IR, bytecode enum, flaw states, and the API for constructing and inspecting agent bytecode.
- Important symbols: `struct agent_expr` owns the byte buffer, architecture/scope, verifier outputs (`flaw`, stack heights, `max_data_size`), register mask, and tracing flags; `enum agent_op` is generated from `gdbsupport/ax.def`; `agent_expr_up` is the owning pointer type.
- Dependencies: `gdbarch` and core GDB scalar types; opcode values come from `ax.def`.
- Integration role: shared contract between bytecode emitters, validators, printers, and architecture-specific pseudo-register hooks.
- Risks: `reg_mask` may be shorter than the architecture register file by design; callers must not assume full coverage. `trace_string`/`tracing` affect codegen policy but are only state, not self-enforcing.
- Study notes: the comments describe the whole design intent clearly: host-side symbolic expressions are lowered into architecture-neutral, symbol-free bytecode for remote agents.

## `sources/binutils-gdb/gdb/ax_cxx_compile_stdcxx.m4`
- Purpose: Autoconf macro that probes compiler support for C++11/14/17/20 and records the needed dialect switch in `CXX_DIALECT`.
- Important configuration: `AX_CXX_COMPILE_STDCXX(VERSION, [ext|noext], [mandatory|optional])`; probes default mode first, then `-std=gnu++NN`, then strict alternatives like `-std=c++NN`, `+std=c++NN`, `-h std=c++NN`, and `-std:c++NN` for MSVC.
- Dependencies: Autoconf/M4 primitives, `AC_COMPILE_IFELSE`, cached probe variables, and the embedded feature-test bodies `_AX_CXX_COMPILE_STDCXX_testbody_*`.
- Integration role: configure-time gatekeeper for baseline language support; exports `HAVE_CXX$VERSION` and `CXX_DIALECT` instead of permanently rewriting `CXX` logic elsewhere.
- Risks: only versions 11/14/17/20 are supported; success permanently appends the chosen switch to `CXX`/`CXXCPP` inside configure logic; feature suites are “baseline” tests, not exhaustive conformance.
- Study notes: GDB’s local customization is important here: unlike upstream macro variants, this one emphasizes substitution of `CXX_DIALECT` for downstream build use.

## `sources/binutils-gdb/gdb/bcache.c`
- Purpose: implements a byte-sequence deduplication cache backed by an obstack plus chained hash table.
- Important symbols: `struct bstring` stores next pointer, 16-bit length, 16-bit “half-hash”, and inline payload; `bcache::insert` performs lookup-or-intern; `expand_hash_table` rehashes into larger bucket arrays; `print_statistics` reports dedup and hash quality.
- Dependencies: `gdb_obstack`, allocation helpers like `xmalloc`/`xfree`, `fast_hash`, and GDB printing APIs.
- Integration role: space-saving infrastructure for immutable, repeated binary payloads elsewhere in GDB.
- Risks: `length` is stored in `unsigned short` with no visible explicit guard in `insert`, so callers passing >65535 bytes would truncate metadata; returned pointers are only safe as read-only interned blobs; hash-table performance depends on the quality of `hash` and `compare`.
- Study notes: the “half hash” optimization is the key design detail; it avoids many `memcmp` calls on long chains while preserving simple chained hashing.

## `sources/binutils-gdb/gdb/bcache.h`
- Purpose: declares the `gdb::bcache` interface and documents the design tradeoffs against generic hash tables.
- Important symbols: templated `insert` overloads accept trivially copyable objects or buffers, `print_statistics`, `memory_used`, and overridable `hash`/`compare`.
- Dependencies: `gdb::Requires<std::is_trivially_copyable<T>>`, obstacks, and the hidden `bstring` storage type.
- Integration role: reusable deduplication utility for read-only binary data across GDB subsystems.
- Risks: deduplication is bytewise, so structure padding must be normalized by callers; mutating returned storage breaks hash-table invariants and can alias unrelated logical objects with identical bytes.
- Study notes: the large comment block is effectively the design rationale and explains why GDB chose this specialized cache over a generic hashtable.

## `sources/binutils-gdb/gdb/bfd-target.c`
- Purpose: wraps a `gdb_bfd_ref_ptr` in a minimal `target_ops` implementation so a BFD can be treated as a file-backed target.
- Important symbols: `target_bfd` overrides `info`, `stratum`, `close`, `xfer_partial`, and `get_section_table`; `target_bfd_reopen` is the factory.
- Dependencies: `target.h`, `exec.h`, `gdb_bfd.h`, `build_section_table`, and `section_table_xfer_memory_partial`.
- Integration role: lets GDB read memory-like contents from BFD sections through the normal target abstraction.
- Risks: only `TARGET_OBJECT_MEMORY` is supported; writes are not handled; lifetime relies on holding `m_bfd` even if the section table is empty.
- Study notes: this is intentionally tiny; the section table is prebuilt from ALLOC sections and then delegated to generic transfer helpers.

## `sources/binutils-gdb/gdb/bfd-target.h`
- Purpose: public declaration for reopening an existing BFD as a `target_ops`.
- Important symbols: `target_bfd_reopen`.
- Dependencies: `gdb_bfd.h` and the `target_ops_up` type from the wider target layer.
- Integration role: narrow API boundary between BFD ownership and target abstraction creation.
- Risks: none visible here beyond the implied requirement that the passed `gdb_bfd_ref_ptr` stay valid through shared ownership.
- Study notes: header scope is deliberately minimal; all behavior lives in the `.c` file.

## `sources/binutils-gdb/gdb/bfin-linux-tdep.c`
- Purpose: Linux OSABI layer for Blackfin, mainly signal-frame unwinding and syscall support.
- Important symbols: `bfin_linux_sigcontext_reg_offset` maps GDB register numbers to `sigcontext` slots; `bfin_linux_sigframe_init` populates a `trad_frame_cache`; `bfin_linux_get_syscall_number` reads `%p0`; `bfin_linux_init_abi` installs tramp unwinder and syscall XML.
- Dependencies: generic Linux ABI init, tramp/trad frame infrastructure, regcache helpers, `xml-syscall.h`, and `bfin-tdep.h`.
- Integration role: plugs Linux-specific unwinding and `catch syscall` behavior into the generic Blackfin architecture.
- Risks: `SIGCONTEXT_OFFSET` and register offsets are hardcoded from kernel headers; any ABI drift would break unwinding. Some registers are intentionally unmapped with `-1`.
- Study notes: this file is a thin adapter; most core architecture behavior is in `bfin-tdep.c`.

## `sources/binutils-gdb/gdb/bfin-tdep.c`
- Purpose: core Blackfin target-dependent architecture support: register model, prologue skipping, frame unwinding, calling convention, breakpoints, and gdbarch registration.
- Important symbols: large opcode constant set for prologue/control-flow decoding; `bfin_frame_cache` and `bfin_frame_unwind`; `bfin_skip_prologue`; `bfin_push_dummy_call`; `bfin_return_value`; pseudo-register handlers for `BFIN_CC_REGNUM`; `bfin_gdbarch_init`.
- Dependencies: regcache/frame/unwind machinery, DWARF2 unwinders, ELF/BFD Blackfin headers, simulator register numbers, OSABI hooks, and `bfin-tdep.h`.
- Integration role: this is the architecture definition that the rest of GDB consults for register typing, stack walking, calls into the inferior, software breakpoints, and DWARF register mapping.
- Risks: prologue recognition is heuristic and bounded by `UPPER_LIMIT`; dummy-call/return-value logic only handles simple scalar/register cases up to 8 bytes; frameless-function detection depends on current PC vs function start and can be sensitive around entry/prologue boundaries.
- Study notes: `bfin_skip_prologue`, `bfin_frame_cache`, and `bfin_push_dummy_call` together explain most of the Blackfin ABI assumptions encoded here.

## `sources/binutils-gdb/gdb/bfin-tdep.h`
- Purpose: declares Blackfin register numbering, ABI enum, and architecture-specific tdep payload.
- Important symbols: `enum gdb_regnum`, `BFIN_NUM_REGS`, `BFIN_NUM_PSEUDO_REGS`, `enum bfin_abi`, `struct bfin_gdbarch_tdep`, and `bfin_abi`.
- Dependencies: `gdbarch.h`.
- Integration role: shared constant/source-of-truth header used by generic Blackfin code and Linux-specific extensions.
- Risks: register numbering is ABI-critical and must stay aligned with remote stubs, DWARF maps, and sigcontext tables.
- Study notes: note that `BFIN_PC_REGNUM` is a remotely managed pseudo-register while `BFIN_CC_REGNUM` is synthesized locally from `ASTAT`.

## `sources/binutils-gdb/gdb/block-selftests.c`
- Purpose: self-tests `blockvector::lookup` and `blockvector::contains`, especially behavior differences with and without an address map.
- Important symbols: `make_block`, `make_map`, `make_blockvector`, and `test_blockvector_lookup_contains`.
- Dependencies: `gdbsupport/selftest.h`, `block.h`, `addrmap.h`, obstacks, and `mdict_create_linear_expandable`.
- Integration role: regression coverage for lexical block lookup semantics, including “holes” in address coverage.
- Risks: intentionally documents a semantic difference: without an addrmap, an address in a hole resolves to the static block; with an addrmap, it resolves to `nullptr`.
- Study notes: this test is a good guide for expected lookup behavior and why addrmaps matter for non-contiguous or sparse block coverage.

## `sources/binutils-gdb/gdb/block.c`
- Purpose: implements lexical block behavior, blockvector lookup, symbol iteration/search, relocation, call-site lookup, and the `maintenance info blocks` command.
- Important symbols: `block::contains`, `linkage_function`, `containing_function`, namespace accessors, `static_link`, `relocate`; `blockvector_for_pc_sect`; iterator helpers for multidicts across included symtabs; `best_symbol`/`better_symbol`; `blockvector::lookup`/`append_block`; `maintenance_info_blocks`.
- Dependencies: `block.h`, symtab/symfile/objfile infrastructure, multidictionary APIs, `addrmap`, C++ support, CLI command registration, inferior/regcache helpers.
- Integration role: central implementation for GDB’s lexical scope model and symbol lookup by PC/name.
- Risks: `blockvector::lookup` falls back to range-based binary search that cannot represent holes unless `m_map` is present; append order is a hard invariant; some lookups are linear (`symbol_at_address`, backward scan after binary search).
- Study notes: the iterator logic for global/static blocks crossing included compilation units is easy to miss but important for symbol visibility semantics.

## `sources/binutils-gdb/gdb/block.h`
- Purpose: defines the block, blockrange, global_block, blockvector, block iterators, and symbol-search helper interfaces.
- Important symbols: `struct block` with start/end, function, superblock, multidict, namespace info, optional `blockranges`, and relative `entry_pc`; `global_block` back-links to `compunit_symtab`; `blockvector` owns ordered blocks plus optional `addrmap_fixed`.
- Dependencies: dictionaries, array views, next-iterator utilities, and opaque symtab/objfile types.
- Integration role: primary data model for lexical scopes and address-to-scope mapping in GDB.
- Risks: `set_scope`/`set_using` do not copy strings/structures and assume obstack-backed lifetime; `entry_pc` is stored as an offset from a computed default, which is compact but subtle for non-contiguous ranges.
- Study notes: the ordering rule “start ascending, end descending” is fundamental because `blockvector::lookup` relies on it for binary search.

## `sources/binutils-gdb/gdb/blockframe.c`
- Purpose: bridges frames, PCs, functions, and blocks; also implements cached “find partial function” lookup.
- Important symbols: `get_frame_block`, `get_pc_function_start`, `get_frame_function`, `find_symbol_for_pc[_sect][_maybe_inline]`, `find_pc_partial_function_sym`, `find_function_entry_range_from_pc`, `block_innermost_frame`, and the `cache_pc_function_*` globals.
- Dependencies: frame/inferior/regcache layers, block and symtab lookups, minimal symbols, overlays, and inline-frame helpers.
- Integration role: the runtime-facing companion to `block.c`, used when the debugger needs current-function/block context from execution state.
- Risks: cache validity depends on `clear_pc_function_cache`; cache keys include mapped PC and section, which is necessary for overlays but easy to misuse conceptually; non-contiguous functions cache only the specific range containing the queried PC.
- Study notes: `get_frame_block` adjusts for inline frames via `frame_inlined_callees`, so “current block” is not just a raw `block_for_pc` result.

## `sources/binutils-gdb/gdb/bpf-tdep.c`
- Purpose: early target-dependent support for BPF/eBPF registers, simple return-value handling, breakpoints, and gdbarch registration.
- Important symbols: `enum bpf_regnum`, register name/type callbacks, `bpf_frame_unwind`, `bpf_sw_breakpoint_from_kind`, `bpf_return_value`, `bpf_gdbarch_init`, and the `set/show debug bpf` command.
- Dependencies: frame/unwind infrastructure, target/disassembly APIs, DWARF register mapping, OSABI hooks, and breakpoint/call-dummy machinery.
- Integration role: baseline architecture plugin allowing GDB to reason about BPF register files and stop points.
- Risks: multiple major stubs remain: `bpf_skip_prologue` does nothing useful, frame unwinding always stops at outermost, and `bpf_push_dummy_call` is unimplemented. Debug logging in `bpf_skip_prologue`/`bpf_push_dummy_call` is unconditional to `gdb_stdlog`, not gated by `bpf_debug_flag`.
- Study notes: this file is more scaffold than finished ABI support; breakpoint encoding and return-value conventions are the only clearly complete pieces.

## `sources/binutils-gdb/gdb/break-catch-exec.c`
- Purpose: implements `catch exec`/`tcatch exec` as target event catchpoints.
- Important symbols: `struct exec_catchpoint`, target hooks `target_insert_exec_catchpoint`/`target_remove_exec_catchpoint`, `breakpoint_hit` matching `TARGET_WAITKIND_EXECD`, and shared parser helper `ep_parse_optional_if_clause`.
- Dependencies: generic breakpoint/catchpoint framework, inferior PID selection, MI async reason reporting, and target waitstatus.
- Integration role: translates exec events from the target into normal breakpoint stop reporting and persistence/recreation behavior.
- Risks: filtering is only via optional condition string and target event kind; `exec_pathname` is only meaningful immediately after a hit.
- Study notes: `ep_parse_optional_if_clause` is reused by other catchpoint files, so its parsing constraints affect multiple commands.

## `sources/binutils-gdb/gdb/break-catch-fork.c`
- Purpose: implements `catch fork` and `catch vfork` catchpoints.
- Important symbols: `struct fork_catchpoint`, `is_vfork`, target insert/remove hooks for fork vs vfork, `breakpoint_hit` matching `TARGET_WAITKIND_FORKED` or `TARGET_WAITKIND_VFORKED`, and `catch_fork_command_1`.
- Dependencies: generic catchpoint framework, target waitstatus, inferior PID handling, MI async reasons.
- Integration role: event-level process-creation stops surfaced through the same breakpoint UI/reporting machinery as other catchpoints.
- Risks: stop reporting only records the child `ptid_t` from the last hit; behavior is tightly coupled to target support for dedicated fork/vfork catchpoints.
- Study notes: creation is centralized through `create_fork_vfork_event_catchpoint`, with command context encoding temporary/permanent and fork/vfork flavor.

## `sources/binutils-gdb/gdb/break-catch-load.c`
- Purpose: implements `catch load` and `catch unload` for shared-library events, with optional regex filtering.
- Important symbols: `struct solib_catchpoint`, `regex`/`compiled`, `check_status` filtering against `current_program_space->added_solibs` or `deleted_solibs`, and `add_solib_catchpoint`.
- Dependencies: breakpoint framework, program-space and solib bookkeeping, regex support, and shlib event breakpoints.
- Integration role: library load/unload monitoring built on top of existing shared-library event handling rather than explicit target insertion.
- Risks: `insert_location`/`remove_location` are no-ops; actual triggering depends on shared-library event machinery already existing. `breakpoint_hit` scans other breakpoints for `bp_shlib_event`, so behavior is coupled to broader breakpoint state.
- Study notes: unlike most catchpoints here, this is mostly post-filtering over program-space solib deltas.

## `sources/binutils-gdb/gdb/break-catch-sig.c`
- Purpose: implements `catch signal` with optional signal-name/number filtering and an “all” mode that can include GDB-internal signals.
- Important symbols: `struct signal_catchpoint`, global `signal_catch_counts`, `insert_location`/`remove_location` updating counts and calling `signal_catch_update`, `catch_signal_split_args`, and `INTERNAL_SIGNAL`.
- Dependencies: breakpoint/infrun infrastructure, signal name/number conversion helpers, CLI completion/styling, and target waitstatus.
- Integration role: aggregates signal-catching requests and pushes the effective mask into the target/runtime layer.
- Risks: counts are process-global in this file, not visibly per-inferior; `catch signal all` includes signals GDB normally treats specially (`SIGTRAP`, `SIGINT`), which can be disruptive.
- Study notes: empty filter has special semantics: catch all “ordinary” signals, while `all` expands that to include internal ones.

## `sources/binutils-gdb/gdb/break-catch-syscall.c`
- Purpose: implements `catch syscall` with filtering by syscall name, number, or group, and per-inferior aggregation of requested catches.
- Important symbols: `struct syscall_catchpoint`; `catch_syscall_inferior_data` registry payload with `any_syscall_count`, per-syscall counts, and total count; `target_set_syscall_catchpoint`; `catch_syscall_split_args`; completion logic for syscall names and `group:` prefixes.
- Dependencies: breakpoint framework, inferior registry, XML syscall metadata (`xml-syscall.h`), target waitstatus, and CLI helpers.
- Integration role: architecture-aware syscall catchpoint layer that can either catch all syscalls or push precise filters to capable targets.
- Risks: support is gated by `gdbarch_get_syscall_number_p`; metadata lookup depends on loaded syscall XML/groups; count cleanup relies on the inferior-exit observer.
- Study notes: this file is a good example of per-inferior breakpoint aggregation, unlike the signal catchpoint’s file-global counting.

## `sources/binutils-gdb/gdb/break-catch-throw.c`
- Purpose: implements C++ exception catchpoints for `catch throw`, `catch catch`, and `catch rethrow`, plus the `$_exception` convenience variable.
- Important symbols: `struct exception_catchpoint` inherits `code_breakpoint`, not `catchpoint`; `exception_functions[]` pairs SystemTap probe names with `__cxa_*` fallbacks; `re_set` tries probes first, then function locations; `check_status` regex-filters exception types; `fetch_probe_arguments`; `compute_exception`.
- Dependencies: breakpoint/location/probe framework, C++ ABI/typeinfo helpers, regex support, MI/CLI reporting, and program-space relocation of breakpoint locations.
- Integration role: exception events are surfaced as ordinary software breakpoints planted at libstdc++ probes or ABI entry points, with type-based post-filtering.
- Risks: heavily depends on libstdc++ SDT probes or fallback symbol presence; type filtering and `$_exception` both rely on probe arguments being available and well-formed; regexp parsing is simple and stops at a whitespace-delimited `if`.
- Study notes: this is architecturally different from the other catchpoint files because the event source is code locations, not target waitstatus event kinds.
