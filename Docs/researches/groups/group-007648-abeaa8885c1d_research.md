## `sources/systemtap/dwflpp.cxx`

- Purpose: implements `dwflpp`, a stateful C++ wrapper around elfutils `libdwfl`/`libdw` for SystemTap. It resolves modules, compilation units, functions, source lines, variables, types, call sites, PLT entries, notes, and probe-safety rules from DWARF and ELF metadata.
- Important symbols:
  - `dwflpp::{setup_kernel,setup_user,get_module_dwarf,focus_on_*}` establish the active module/CU/function context and load DWARF.
  - Cache builders and iterators such as `iterate_over_cus`, `iterate_over_functions`, `iterate_over_inline_instances`, `iterate_over_call_sites`, `get_die_parents`, `get_cu_lines_sorted_by_lineno`, and `check_cu_entry_pc` reduce repeated libdw traversals.
  - Type/variable resolution flows through `declaration_resolve`, `find_variable_and_frame_base`, `translate_location`, `translate_components`, `translate_final_fetch_or_store`, and `translate_pointer`.
  - Probe-target selection helpers include `iterate_over_srcfile_lines`, `iterate_over_labels`, `iterate_over_callees`, `resolve_prologue_endings`, `function_entrypc`, and `die_entrypc`.
  - Safety filters are centralized in `blocklisted_p`, `build_kernel_blocklist`, `build_user_blocklist`, `get_blocklist_section`, and `in_kprobes_function`.
- Dependencies/configuration:
  - Heavy dependence on elfutils APIs: `dwfl_module_getdwarf`, `dwarf_getscopes`, `dwarf_getlocation_addr`, `dwfl_module_return_value_location`, `dwfl_module_dwarf_cfi`, `dwfl_module_eh_cfi`, `dwfl_module_getsymtab`, ELF section/program-header iteration, and regex/glob/fnmatch helpers.
  - Coupled to SystemTap infrastructure via `systemtap_session`, semantic-error reporting, tokenized symbol expressions, `location_context`, RPM/debuginfo lookup, spawned `ldd`-style library discovery, and session verbosity/guru-mode flags.
  - Contains architecture/compiler-specific handling: supported `.plt` decoding for `EM_386`, `EM_X86_64`, `EM_ARM`, `EM_AARCH64`; GCC-version and `-mfentry` heuristics in `resolve_prologue_endings`, `has_valid_locs`, and `pr15123_retry_addr`.
- Integration role: this is the DWARF/ELF semantic engine used after higher-level probe parsing. It bridges probe expressions like locals, returns, members, arrays, enums, source-line probes, and callee relationships into concrete addresses or location programs SystemTap can emit/use.
- Risks:
  - Highly stateful API: many methods assume `module`, `cu`, and `function` have already been focused correctly; misuse can silently affect later lookups.
  - Manual ownership and raw-pointer caches are pervasive; destructor cleanup is explicit and correctness depends on consistent allocation patterns.
  - Several heuristics are compiler-, version-, and architecture-sensitive; wrong assumptions can misresolve line records, prologue ends, or variable locations.
  - `iterate_over_libraries` shells out to the runtime loader and parses text output, which is brittle and interpreter allowlist based.
  - Some features intentionally support only partial architectures or ELF layouts, for example `.plt` probing and blocklist section logic.
- Study notes:
  - Read this file as four subsystems: module/CU/function discovery, caching/indexing, location-expression translation, and probe-safety filtering.
  - The most central execution path for variable access is `find_variable_and_frame_base` -> `translate_location` -> `translate_components` -> `translate_final_fetch_or_store`.
  - Inline/call-site support is substantial: abstract-origin handling, physical-vs-logical scope walking, and external callee recovery are key to nontrivial probes.
  - Error reporting is rich and often includes DIE offsets, source locations, and alternative line/location suggestions; that is part of the intended UX contract.

## `sources/systemtap/dwflpp.h`

- Purpose: declares the `dwflpp` interface, its cache/container types, and related metadata structs used to query DWARF/ELF information for SystemTap probe translation.
- Important symbols:
  - Core structs: `module_info`, `module_cache`, `base_func_info`, `func_info`, and `inline_instance_info`.
  - Main class: `dwflpp`, which exposes module/CU/function focus management, iteration APIs, type/location resolution, line matching, blocklist checks, relocation, and compiler/debug-info heuristics.
  - Public enums: `lineno_t` controls source-line matching mode (`ABSOLUTE`, `RELATIVE`, `WILDCARD`, `ENUMERATED`); `info_status` tracks DWARF/symtab availability.
  - Internal cache typedefs model the repository’s main lookup strategy: CU lists per `Dwarf*`, functions per CU/module, inline/call-site indexes, DIE-parent maps, source-file line caches, and entry-PC sets.
- Dependencies/configuration:
  - Includes project headers for config, DWARF wrappers, elaboration/session state, setupdwfl, and string interning.
  - Depends on elfutils C APIs and POSIX regex types.
  - Defines compatibility constants for `EM_AARCH64` and `EM_RISCV`, plus a `write_uleb128` macro for ABI-style encoding.
- Integration role: this header is the contract between DWARF lookup code and the rest of SystemTap. The templated `iterate_over_*` wrappers provide type-safe callback adaptation on top of `void*`-style elfutils callback conventions, making `dwflpp` the reusable façade other translator components call into.
- Risks:
  - The class exposes mutable “current focus” state (`module`, `cu`, `function`, `module_name`, `function_name`), so callers must obey sequencing assumptions not enforced by the type system.
  - Ownership is non-obvious: many caches store raw pointers and `module_info*`, implying destructor discipline matters.
  - Several private helpers are large semantic building blocks (`translate_*`, `find_variable_and_frame_base`, `get_cfa_ops`) but are only constrained by conventions, not narrower interfaces.
- Study notes:
  - Start with the public API groups: setup/focus, iteration, source-line resolution, local/return/pointer resolution, and blocklisting.
  - Then map the private members to those APIs: each cache typedef corresponds to a specific expensive DWARF traversal optimized in the implementation.
  - The header makes clear that `dwflpp` is not just a reader; it also prepares translated `location` programs for later code generation/execution.
