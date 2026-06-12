# Research: sources/gcc/gcc/cobol/cobol1.cc

## Purpose
`cobol1.cc` is the GCC COBOL frontend's language-hook implementation. It defines placeholder GTY language nodes required by GCC, registers builtin functions and frontend type nodes, handles COBOL-specific options, maps machine modes to tree types, mangles assembler names, and installs the final `lang_hooks` table.

## Important APIs/Data Structures
- `lang_type`, `lang_decl`, `lang_identifier`, `lang_tree_node`, and `language_function` satisfy GCC garbage-collection and PCH expectations.
- `gfc_define_builtin` and `create_our_type_nodes_init` initialize builtin declarations and reusable tree constants.
- `cobol_langhook_init`, `cobol_langhook_init_options_struct`, `cobol_langhook_handle_option`, `cobol_langhook_parse_file`, and `cobol_langhook_type_for_mode` form the main hook surface.
- `cobol_name_mangler` and `cobol_set_decl_assembler_name` implement COBOL-to-assembler naming rules.
- The global `lang_hooks` instance binds all of the above into GCC.

## Control Flow
Frontend startup enters `cobol_langhook_init`, which builds common GCC tree nodes, frontend constants, and a small builtin set. Option processing routes through `cobol_langhook_handle_option`, where `-D`, include/copybook paths, charset settings, debug flags, exception lists, dialect selection, preprocessing, and warning options all trigger frontend-specific side effects. Parsing later enters through `cobol_langhook_parse_file`, and symbol emission consults `cobol_set_decl_assembler_name` when names must be materialized.

## Dependencies
This file depends on GCC tree/langhook infrastructure, diagnostic/option systems, target info, string pooling, and many COBOL frontend headers. It also reaches into `libgcobol` for exception tables, IO, and shared definitions.

## Integration Points
It is the frontend's primary contract with GCC proper. The parser, copybook system, exception system, warning IDs from `cbldiag.h`, and runtime helper expectations all feed through this file's option handling and hook registration.

## Risks
`cobol_langhook_handle_option` is a large side-effect switch, so new options or warning mappings are easy to miswire. The file also contains intentional `gcc_unreachable()` placeholders for hooks GCC expects but this frontend does not currently use; if GCC starts calling them in a new path, the failure mode becomes an ICE.

## Test/Build Signals
Signals include successful frontend initialization, correct option parsing, stable warning behavior, proper assembler names for COBOL identifiers, and successful generation of `gt-cobol-cobol1.h`/`gtype-cobol.h`-dependent builds. Regressions are likely to show up as bootstrap failures, option test failures, or name-mangling mismatches in generated assembly.
