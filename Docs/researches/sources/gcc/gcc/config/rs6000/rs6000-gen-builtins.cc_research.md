# Research: sources/gcc/gcc/config/rs6000/rs6000-gen-builtins.cc

## Purpose
This file is a standalone code generator used during the GCC build to convert RS/6000 built-in specification files into generated backend sources. It parses `rs6000-builtins.def` and `rs6000-overload.def`, validates their syntax and cross-references, and emits three outputs: a generated header of enums and declarations, an initialization source file for builtin/overload tables, and a `rs6000-vecdefines.h` alias header for vector overload macros.

## Important APIs and data structures
The generator uses several internal tables to represent parsed input:
- `bifdata bifs[]` for builtin entries, each holding stanza, function kind, parsed prototype, builtin ID, pattern name, attributes, and generated function-type descriptor ID.
- `ovlddata ovlds[]` and `ovld_stanza ovld_stanzas[]` for overload groups and instances.
- `prototype`, `typeinfo`, `typelist`, and `attrinfo` to represent parsed signatures and builtin attributes.
- `rbt_strings` trees (`bif_rbt`, `ovld_rbt`, `fntype_rbt`, `bifo_rbt`) for duplicate detection, sorted output, and function-type deduplication.

The file’s top-level API is its `main` function, but the important internal phases are:
- line management and diagnostics (`advance_line`, `consume_whitespace`, `real_line_pos`, `bif_diag`, `ovld_diag`),
- type/prototype parsing (`match_type`, `parse_args`, `parse_prototype`),
- stanza parsing (`parse_bif_stanza`, `parse_ovld_stanza`),
- output emission (`write_header_file`, `write_init_file`, `write_defines_file`).

## Control flow
The generator starts in `main` by validating its five-path argument contract, opening the two input files and three output files, allocating escape-newline buffers, and initializing four red-black trees.

Parsing happens in two passes:
- `parse_bif` repeatedly reads built-in stanzas. Each stanza header maps a textual enable condition such as `altivec` or `power10` into an internal enum, then `parse_bif_entry` reads two-line builtin entries, records IDs, validates uniqueness, builds a compact function-type descriptor string, and stores attribute bits.
- `parse_ovld` then reads overload stanzas. Each stanza header defines the overload group ID, exported macro name, backend builtin name, and optional `#ifdef`. Each overload entry parses a prototype, validates that its builtin ID already exists in the builtin tree, and records a unique overload-instance ID.

Output generation then proceeds in three stages:
- `write_header_file` emits enums, structs, bit masks, arrays, and function prototypes into the generated `rs6000-builtins.h`.
- `write_init_file` emits static builtin and overload metadata tables plus the `rs6000_init_generated_builtins` function. That function reconstructs `tree` function types, adds builtin declarations, applies purity/readonly flags, and handles optional availability of `_Float128` and decimal float types.
- `write_defines_file` emits public `#define` aliases for overload names, optionally guarded by stanza-specific `#ifdef` tokens.

Any parse or write failure calls `delete_output_files` so stale partial outputs do not satisfy build dependencies accidentally.

## Dependencies
This file depends on the external spec-file grammar embodied in `rs6000-builtins.def` and `rs6000-overload.def`. The comments at the top are effectively part of the interface contract for those files.

It also depends on the local `rbtree.h` helper for ordered string sets/maps, and on the generated outputs matching the expectations of the rest of the RS/6000 backend, especially consumers of `rs6000-builtins.h`, `rs6000-builtins.cc`, and `rs6000-vecdefines.h`.

The emitted initialization code assumes GCC tree/type globals such as `float128_type_node`, decimal-float nodes, `add_builtin_function`, and `build_function_type_list` exist with the names encoded in `type_map`.

## Integration points
This file integrates into the build system, not the runtime compiler path. The generated files become part of the RS/6000 backend and are consumed by code that expands builtins, resolves overloads, and exposes Altivec/VSX vector APIs.

The `type_map` and emitted enums are a key integration boundary: the generator compacts parsed prototype syntax into token strings like `v4si_ftype_v4si_v4si`, then the generated source reconstructs those into GCC `tree` function types used by builtin declaration and overload resolution.

The overload defines file integrates with public vector headers such as `altivec.h`, giving source-level names to backend overload entries.

## Risks
The main risk is grammar drift. The builtin and overload spec files have a custom parser here rather than reusing a general parser, so any syntax extension requires coordinated changes in both the specs and this program.

Type encoding is also fragile. `construct_fntype_id`, `type_map`, and `write_fntype_init` must stay mutually consistent. A missing token mapping or inconsistent encoding will either crash generation or emit invalid generated code.

Cross-file consistency matters: overload entries must reference builtin IDs already seen in the builtin file, and output enum ordering depends on red-black-tree traversal plus the separate `bif_order` reconstruction. Changing sort or insertion assumptions can perturb generated enum numbering or overload linkage.

The generator contains deliberate guards for optional target types like `_Float128` and decimal float nodes. If new optional types are added without similar guards, the generated backend may compile on some configurations and fail on others.

## Test/build signals
This file has strong build-time signals because it is a standalone host tool. Success requires:
- successful host compilation of the generator,
- successful parsing of both `.def` inputs,
- successful emission of all three output files,
- successful compilation of the generated RS/6000 backend files afterward.

Useful regression signals include:
- golden-diff or checked-in generated output comparisons after spec changes,
- failure tests for malformed stanza headers, duplicate IDs, unknown attributes, and missing builtin references from overload files,
- backend tests that prove generated builtin enums and overload tables still match expansion code.
