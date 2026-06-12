# Research: sources/gcc/gcc/fortran/module.cc

## Purpose

This file implements GNU Fortran module and submodule serialization for `USE`/module interoperability. It parses `USE` and `SUBMODULE` statements, resolves rename and `ONLY` clauses, reads `.mod`/`.smod` files into compiler data structures, writes module files for the current namespace, and synthesizes selected intrinsic modules such as `iso_fortran_env` and `iso_c_binding` when those are not loaded from disk.

At a higher level, `module.cc` is the persistence boundary between one compilation unit and another: it turns internal symbols, namespaces, interfaces, derived types, OpenMP/OpenACC metadata, commons, equivalence sets, and expressions into a stable on-disk module format, then reconstructs them later while preserving cross-reference identity.

## Important APIs And Data Structures

### Primary entry points

- `gfc_match_use` parses a Fortran `USE` statement into a `gfc_use_list`, including module nature, `ONLY`, renames, and operator imports (`sources/gcc/gcc/fortran/module.cc:529`).
- `gfc_match_submodule` parses `SUBMODULE` declarations and derives both logical module names and `.smod` filenames (`sources/gcc/gcc/fortran/module.cc:762`).
- `gfc_use_modules` coalesces pending `USE` requests, removes duplicate intrinsic operator renames, and processes each module through `gfc_use_module` (`sources/gcc/gcc/fortran/module.cc:7888`).
- `gfc_use_module` resolves whether a requested module is intrinsic vs non-intrinsic, opens the module file or synthesizes intrinsic symbols, validates the module header/version, then invokes the module reader (`sources/gcc/gcc/fortran/module.cc:7658`).
- `gfc_dump_module` is the public write-side entry point; it emits the current module and may also emit a companion `.smod` view (`sources/gcc/gcc/fortran/module.cc:6917`).
- `dump_module` performs the concrete file write, including gzip output, header emission, serialization, and CRC comparison against the old file to avoid unnecessary replacement (`sources/gcc/gcc/fortran/module.cc:6804`).

### Core serialization state

- `pointer_info` is the key identity-tracking structure. It maps in-memory pointers to stable integers during output and stable integers back to pointers during input, with deferred fixups for forward references and symbol-specific metadata such as true name, defining module, namespace id, symtree fixups, and read/write state.
- `module_locus` snapshots parser position in the module buffer so multi-pass readers can skip sections and later return to them.
- `true_name` indexes already-known symbols by `(module, true_name)` so repeated imports can reuse existing symbols instead of reconstructing duplicates.
- Global state such as `module_fp`, `module_name`, `submodule_name`, `module_content`, `iomode`, `gfc_rename_list`, `module_list`, `pi_root`, `symbol_number`, and `current_intmod` carries context across the read/write pipeline.

### Parser and format helpers

- The module file format is a Lisp-like stream of atoms: names, integers, strings, and parentheses.
- `parse_atom`, `peek_atom`, `require_atom`, `parse_string`, `parse_integer`, and `parse_name` implement low-level tokenization on the decompressed module buffer.
- `write_atom` and `write_char` perform the inverse operation and enforce line wrapping for output.
- `skip_list` is important to the reader’s staged design: it can skip whole balanced subtrees without decoding their internal schema.

### Mid-level `mio_*` serializers

- The `mio_*` family is the file’s schema layer. Each routine is dual-mode and switches on `iomode` to either write or read the same logical structure.
- Central routines include `mio_symbol` for full symbol payloads (`sources/gcc/gcc/fortran/module.cc:4894`), `mio_expr` for expressions (`sources/gcc/gcc/fortran/module.cc:3752`), `mio_symbol_attribute`, `mio_typespec`, `mio_component_list`, `mio_formal_arglist`, `mio_ref_list`, `mio_interface_rest`, and multiple OpenMP/type-bound-procedure serializers.
- `mio_pointer_ref`, `mio_symbol_ref`, `mio_symtree_ref`, and `mio_namespace_ref` bridge higher-level objects onto the pointer/fixup system.

### Module-specific loaders/writers

- `read_module` is the top-level staged module loader (`sources/gcc/gcc/fortran/module.cc:5681`).
- `write_module` is the top-level staged module writer (`sources/gcc/gcc/fortran/module.cc:6676`).
- Specialized section handlers include `load_operator_interfaces`, `load_generic_interfaces`, `load_commons`, `load_equiv`, and `load_omp_udrs` (`sources/gcc/gcc/fortran/module.cc:5068`, `5126`, `5259`, `5306`, `5376`).

## Control Flow

### Parsing `USE` and `SUBMODULE`

`gfc_match_use` builds a deferred `gfc_use_list` rather than loading a module immediately. It records source location, module-kind constraints (`INTRINSIC`/`NON_INTRINSIC`), `ONLY` state, rename mappings, generic/operator imports, and conflict diagnostics. The pending list is later processed in bulk by `gfc_use_modules`, which merges duplicate requests for the same module and appends rename lists before any file I/O.

`gfc_match_submodule` constructs chained ancestor module names and corresponding submodule filenames. It stores these as synthetic `USE` records so submodule compilation can pull ancestor data from the final `.smod` artifact.

### Reading a module

`gfc_use_module` is the read-side driver.

1. It selects a filename based on module vs submodule context.
2. It prefers a non-intrinsic `.mod`/`.smod` file unless the request explicitly says `INTRINSIC`.
3. If no file is found and intrinsic loading is allowed, it either synthesizes well-known intrinsic modules (`iso_fortran_env`, `iso_c_binding`) or opens intrinsic module search paths and tags IEEE-family modules with an intrinsic module id.
4. It inflates the gzip file into memory with `read_module_to_tmpbuf` (`sources/gcc/gcc/fortran/module.cc:7408`), validates the `GFORTRAN module version` header, rejects incompatible module versions, and blocks self-import of a module currently being built.
5. It initializes the pointer-identity tree and true-name tree, then calls `read_module`.

`read_module` is intentionally multi-pass.

1. It records cursor locations for the operator-interface and OpenMP sections, then skips them initially.
2. It scans the symbol table section once to create `pointer_info` placeholders for every serialized symbol and opportunistically binds already-loaded symbols by true name.
3. It scans the symtree section to decide which imported names are actually visible after `ONLY`, rename, accessibility, vtab/vtype exceptions, PDT exceptions, and ambiguity checks.
4. It rewinds to the deferred sections and loads intrinsic operator interfaces, user operators, generic interfaces, common blocks, equivalence sets, and OpenMP UDRs.
5. It repeatedly calls `load_needed` until no additional deferred symbols are required. This recursively materializes symbols, namespaces, and dependent references by following fixups.
6. It validates that requested rename/`ONLY` imports were satisfied and then runs `read_cleanup` to create hidden symtrees for used-but-unreferenced symbols and free unused symbol objects.

This staged order matters. Symbols are not loaded eagerly because interface lists and symtrees can refer to them before they are materialized, and ambiguity decisions depend on the already-populated namespace view.

### Writing a module

`gfc_dump_module` decides whether the current compilation unit should emit a `.mod`, a `.smod`, or both. It first writes the normal module. If the unit is a module containing module procedures, it also writes a `.smod` view with privacy checks disabled via `dump_smod`.

`dump_module` opens a temporary gzip file, emits a stable header using `lbasename (gfc_source_file)`, initializes pointer numbering, and invokes `write_module`. After closing the gzip stream, it reads CRC32 trailers from the old and new module files with `read_crc32_from_module_file` (`sources/gcc/gcc/fortran/module.cc:6759`). If the payload did not change, it removes the temp file; otherwise it atomically replaces the old module.

`write_module` emits sections in the same structural order expected by the reader:

1. intrinsic operator interfaces
2. user operators
3. generic interfaces
4. common blocks
5. equivalence sets
6. OpenMP UDRs
7. symbol records
8. symtree export records

Public symbols in the main namespace are written first by `write_symbol0`. If serializing one symbol causes private dependencies to become reachable, `write_symbol1` drains those deferred writes in stable pointer-id order so module output is reproducible.

### Schema-level object handling

The `mio_*` layer handles recursive object graphs. `mio_expr` serializes expression kinds, type specs, operand trees, constructors, symbol references, string payloads, GMP/MPFR values, and PDT parameter lists. `mio_symbol` serializes attributes, components, types, formal namespaces, common-block links, array specs, result variables, Cray pointers, derived-type namespaces, namelists, intrinsic-module provenance, and selected OpenMP declarations. Pointer-bearing fields are routed through pointer ids so cycles and forward references remain reconstructible.

## Dependencies

### Internal compiler dependencies

- `gfortran.h` provides most front-end types such as `gfc_symbol`, `gfc_namespace`, `gfc_expr`, `gfc_symtree`, `gfc_use_list`, and many allocation/query helpers.
- `match.h`, `parse.h`, and `scanner.h` support source-level statement parsing and diagnostics.
- `arith.h` and GMP/MPFR-backed helpers support serialization of exact numeric constants.
- `constructor.h` supports array/structure constructor rebuilding.
- `stringpool.h` and GCC tree/string interners are used for pooled string identity and binding labels.
- Generic balanced-binary-tree helpers (`BBT_HEADER`, `gfc_insert_bbt`) underpin pointer, true-name, and written-common indexes.

### External/library dependencies

- `zlib.h` and `gz*` APIs are used for compressed module file I/O.
- Standard C file APIs are used for CRC trailer extraction from gzip files.

### Generated definition files

- `iso-c-binding.def` and `iso-fortran-env.def` define intrinsic module inventories that are expanded into symbol creation code.

## Integration Points

- Parser integration: `gfc_match_use` and `gfc_match_submodule` are called while parsing Fortran source to queue import work.
- Namespace/symbol-table integration: the loader mutates `gfc_current_ns`, its symtree roots, operator tables, common blocks, equivalence lists, and OpenMP UDR trees.
- Intrinsic-module integration: `gfc_use_module` can bypass filesystem loading and synthesize compiler-known module symbols directly.
- Dependency-generation integration: opening module files records dependencies/targets through `gfc_cpp_add_dep` and `gfc_cpp_add_target`.
- Submodule integration: `.smod` naming and `dump_smod` alter accessibility rules and exported content.
- Semantic analysis integration: loaded symbols are marked `use_assoc`, `use_only`, `use_rename`, `from_intmod`, and related flags that later semantic passes consume.

## Risks

- The file is highly stateful. Shared globals such as `iomode`, `module_name`, `module_content`, `gfc_rename_list`, and parser cursors make correctness depend on strict call ordering and cleanup discipline.
- Read-side correctness depends on the module schema staying exactly aligned across many `mio_*` routines. A small field-order mismatch can silently corrupt later sections.
- The pointer/fixup system is subtle. Missing `associate_integer_pointer` or unresolved fixups turn into fatal internal errors or dangling references late in processing.
- The loader is intentionally multi-pass and uses `skip_list`/cursor rewinds. That is efficient, but it makes local changes easy to break if section order or nesting changes.
- Accessibility and ambiguity behavior is nontrivial, especially with generics, renames, vtabs/vtypes, PDT-generated symbols, hidden symtrees, and submodule host association.
- There appears to be a concrete deserialization bug in `mio_omp_declare_variant`: the input path stores `omp_num_args_plus` twice and never assigns `omp_num_args_minus`, which risks corrupted OpenMP adjust-args state on reload (`sources/gcc/gcc/fortran/module.cc:4758`-`4762`).
- The file mixes hard failures (`gfc_fatal_error`, `bad_module`) with recoverable diagnostics. Corrupt modules generally abort processing rather than degrade gracefully.

## Test/Build Signals

- Module compatibility is explicitly version-gated through `MOD_VERSION` and `COMPAT_MOD_VERSIONS`; incompatible files are rejected during header parsing.
- Write-side reproducibility is a design goal. Symbol dependencies are emitted in stable pointer-id order, and output replacement is gated by gzip CRC32 comparison so unchanged modules are not rewritten.
- The header uses `lbasename (gfc_source_file)` to avoid embedding build-path variability in module files.
- There are many internal consistency checks and fatal assertions: unresolved fixups, impossible enum values, malformed atoms, component mismatches for reused derived types, and unexpected schema states all fail fast.
- The file contains multiple comments warning that some routines must stay in sync with `read_module` or the serialized symbol layout, which is a strong maintenance signal that regression tests around module round-tripping are important.
- Practical test coverage for this file should include round-tripping of renamed imports, `USE, ONLY`, submodules, derived types with components/type-bound procedures/finalizers, common/equivalence data, intrinsic modules, and OpenMP/OpenACC serialization paths.
