## `sources/binutils-gdb/gdb/gdbarch-gen.h`
- Purpose: generated public declaration surface for `gdbarch` accessors, setters, predicates, and hook function typedefs. It is the concrete C/C++ API consumed by GDB core and target-dependent backends.
- Important symbols/configuration: split between pre-initialized info fields (`gdbarch_bfd_arch_info`, `gdbarch_byte_order`, `gdbarch_osabi`, `gdbarch_target_desc`) and target-supplied fields/hooks such as register access, unwinding, breakpoints, corefile support, displaced stepping, memory tagging, SystemTap/DTrace parsing, syscall decoding, and shadow-stack support.
- Dependencies: relies on `struct gdbarch` plus many GDB types declared elsewhere (`frame_info_ptr`, `regcache`, `type`, `objfile`, `ui_file`, `bfd`, `thread_info`, `target_ops`, etc.). It is included by [gdbarch.h](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/gdbarch.h).
- Integration role: this is effectively the generated ABI layer for architecture hooks. Target code calls `set_gdbarch_*` during init; generic code calls `gdbarch_*` wrappers/predicates afterward.
- Risks: manual edits are lost on regeneration; deprecated hooks still exist beside replacements, so readers must distinguish current vs legacy paths; optional hooks use `_p` predicates and must be checked by callers where required.
- Study notes: do not study this file in isolation first. The semantics come from [gdbarch_components.py](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/gdbarch_components.py) and [gdbarch.py](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/gdbarch.py).

## `sources/binutils-gdb/gdb/gdbarch-selftests.c`
- Purpose: self-tests for core `gdbarch` contract assumptions, especially register conversion hooks, register naming, and stack growth semantics.
- Important symbols/configuration:
  - `register_to_value_test`: iterates builtin scalar/float/string-ish types against all cooked registers; if `gdbarch_convert_register_p` allows a pairing, it round-trips through `gdbarch_value_to_register` and `gdbarch_register_to_value`.
  - `register_name_test`: enforces `gdbarch_register_name` never returns `nullptr`, and non-empty names are unique.
  - `check_stack_growth`: validates `gdbarch_inner_than` defines exactly one direction for stack growth.
  - `INIT_GDB_FILE`: registers the tests for every architecture.
- Dependencies: selftest framework, `selftest-arch.h`, mock target context, builtin types, float formatter `target_float_from_string`, and runtime frame access via `get_current_frame`.
- Integration role: protects the generated/declared `gdbarch` API from backend regressions by asserting behavior all architecture implementations should satisfy.
- Risks: coverage is narrow relative to the size of `gdbarch`; tests only exercise combinations where `convert_register_p` returns true; mock-context/frame setup may not expose failures that appear only on real targets or unwind paths.
- Study notes: this file is useful for identifying invariants the rest of GDB assumes, especially around `register_name`, `register_to_value`, and `inner_than`.

## `sources/binutils-gdb/gdb/gdbarch.h`
- Purpose: primary hand-written header for GDB’s dynamic architecture subsystem. It defines the lifecycle, registration model, typed tdep storage, enums, helper APIs, and then pulls in the generated hook declarations.
- Important symbols/configuration:
  - `gdbarch_tdep_base` / `gdbarch_tdep_up`: RTTI-enabled base for architecture-private data.
  - `gdbarch_tdep<T>`: typed accessor using `gdb::checked_static_cast`.
  - `gdbarch_info`: architecture selection inputs (`bfd_arch_info`, endianness, `abfd`, `osabi`, target description).
  - Registration/lifecycle: `gdbarch_register`, `gdbarch_alloc`, `gdbarch_free`, `gdbarch_update_p`, `gdbarch_find_by_info`.
  - Helpers: `gdbarch_num_cooked_regs`, `gdbarch_stack_grows_down`.
  - Enums: `function_call_return_method`, `memtag_type`, `call_dummy_location_type`.
- Dependencies: broad cross-cut across GDB core: frames, disassembly, inferior run control, solib handling, registry, memory-region APIs, and `regcache`.
- Integration role: central contract between per-architecture `*-tdep.c` code and the generic debugger core. It owns architecture object creation, typed backend-private state, and generated hook exposure.
- Risks: high coupling; inline helpers encode assumptions, e.g. stack growth derives solely from `gdbarch_inner_than`; because the public hook surface is generated, stale generated files or misunderstood metadata can mislead readers.
- Study notes: read this before the generated header. Follow the path `gdbarch_register`/`gdbarch_alloc` plus `set_gdbarch_*` calls to understand how backends populate the object.

## `sources/binutils-gdb/gdb/gdbarch.py`
- Purpose: code generator for `gdbarch-gen.h` and `gdbarch-gen.c`.
- Important symbols/configuration:
  - `indentation` and `maybe_space`: formatting helpers for generated C/C++ declarations.
  - `info` / `not_info`: split components into preinitialized `Info` fields vs target-populated fields.
  - Generation steps:
    - emit declarations to `gdbarch-gen.h`;
    - emit `struct gdbarch`, allocation, verification, dump logic, predicates, wrappers, and setters to `gdbarch-gen.c`.
  - `verify_gdbarch`: applies postdefaults and validates required hooks/values based on metadata.
  - `implement=False`: suppresses wrapper emission for hooks like legacy `return_value`.
- Dependencies: `gdbarch_components` for side-effect registration, `gdbarch_types` for metadata classes, `gdbcopyright` for boilerplate, `textwrap` for comments.
- Integration role: this is the single generator translating declarative hook metadata into actual compiled interface code and validation logic.
- Risks: import-order and global side-effect design are fragile; it writes directly to files in the current directory; metadata bugs become generated API/validation bugs; `gdbcopyright.copyright` and component expressions are trusted blindly.
- Study notes: the most important logic is not formatting but `verify_gdbarch` generation and the different wrapper behavior for `Value`, `Function`, and `Method`.

## `sources/binutils-gdb/gdb/gdbarch_components.py`
- Purpose: declarative schema for every field and hook in `struct gdbarch`.
- Important symbols/configuration:
  - Uses `Info`, `Value`, `Function`, and `Method` constructors to register components in import order.
  - Metadata drives generation and validation: `comment`, `predicate`, `predefault`, `postdefault`, `invalid`, `param_checks`, `result_checks`, `implement`, `unused`.
  - Examples of nontrivial policy:
    - `register_name` enforces `regnr` bounds and non-null result.
    - `return_value_as_value` encodes a consistency rule relative to `return_value`.
    - displaced-stepping hooks have cross-field validity constraints.
    - many hooks provide generic defaults rather than being mandatory.
- Dependencies: only `gdbarch_types`, but semantically depends on many default helper functions existing in the C++ implementation generated/compiled elsewhere.
- Integration role: authoritative source of truth for the generated `gdbarch` API, default values, verification rules, and dump behavior.
- Risks: very large metadata surface; mistakes here silently change generated behavior across GDB; side-effect registration means ordering is implicit; some hooks are marked unused or deprecated, which can obscure current design intent.
- Study notes: this is the best file for understanding what each hook means and whether it is mandatory, optional, defaulted, or legacy.

## `sources/binutils-gdb/gdb/gdbarch_types.py`
- Purpose: minimal Python metamodel used by the generator and component schema.
- Important symbols/configuration:
  - `join_type_and_name`, `join_params`: produce C declaration strings with pointer/reference spacing handled heuristically.
  - `Component`: base metadata holder; appends itself to global `components`; validates that `void` functions do not declare `result_checks`.
  - `Value.init_value`: default initialization policy (`false`, `nullptr`, or `0` unless `predefault` exists).
  - `Function`: provides typedef name generation, formal parameter lists, forwarding actuals, and default init to `nullptr`.
  - `Method`: same as `Function` but injects `gdbarch` as the first call argument and first formal parameter for generated typedefs/wrappers.
  - `components`: global registry populated by import-time side effects.
- Dependencies: only Python `typing`.
- Integration role: defines the small DSL that [gdbarch_components.py](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/gdbarch_components.py) uses and that [gdbarch.py](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/gdbarch.py) consumes.
- Risks: global mutable registry makes imports stateful; declaration formatting is string-based and simplistic; initialization rules are heuristic and type-text-sensitive.
- Study notes: understanding `Function` vs `Method` is essential, because it explains why some generated function pointer types include `struct gdbarch *` and others do not.

## `sources/binutils-gdb/gdb/gdbcopyright.py`
- Purpose: helper to generate the standardized banner block inserted at the top of generated files.
- Important symbols/configuration:
  - `copyright(tool, description)`: opens the generator source file named by `tool`, extracts its `# Copyright (C) ...` line, and embeds it into a C comment block along with a regeneration command.
- Dependencies: plain file I/O only.
- Integration role: keeps generated-file headers synchronized with the generator script’s copyright years and embeds the correct `./tool` regeneration hint.
- Risks: assumes the source file is readable from the current working directory and contains an exact `# Copyright (C) ` prefix; if not found, `dateline` would be unset.
- Study notes: small utility, but it explains why generated files track the generator’s copyright range rather than duplicating hard-coded text.

## `sources/binutils-gdb/gdb/gdbcore.h`
- Purpose: machine-independent declarations for core-file handling and inferior memory/code access in GDB.
- Important symbols/configuration:
  - Memory helpers: `read_memory`, `read_stack`, `read_code`, integer readers/writers, `read_memory_typed_address`, `memory_error`, `memory_error_message`.
  - Exec/core commands and state: `have_core_file_p`, `core_file_command`, `exec_file_attach`, `exec_file_locate_attach`, `validate_files`, `validate_exec_file`, `write_files`, `gnutarget`.
  - `thread_section_name`: helper for per-thread core note section naming (`NAME` vs `NAME/LWP`).
  - Core mapping types:
    - `core_target_mapped_file_info`: build-id plus resolved backing filename.
    - `core_mapped_file` and nested `region`: file/build-id plus mapped address regions, with `mem_ranges()` normalization.
  - Lookup/read APIs: `core_target_find_mapped_file`, `gdb_read_core_file_mappings`, `get_inferior_core_bfd`.
- Dependencies: `bfd.h`, `exec.h`, `target.h`, plus `gdbarch`, `ptid_t`, `mem_range`, `inferior`, and build-id types via included headers.
- Integration role: shared header between generic memory/core logic and architecture-aware code. Several `gdbarch` hooks in the other files feed into these corefile/memory operations.
- Risks: many APIs assume the current inferior/corefile context is already correct; several routines are error-throwing rather than status-returning; mapped-file handling mixes filename and build-id identity, so callers must not assume filenames are always present.
- Study notes: pair this with the `gdbarch` corefile hooks (`read_core_file_mappings`, `core_*`, memory-tag section helpers) to understand where architecture-specific behavior plugs into generic core support.
