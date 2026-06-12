# Research: sources/gcc/gcc/m2/gm2-lang.cc

## Purpose
Implements GCC language hooks, option handling, include-path setup, parsing entry points, and genericization for the GNU Modula-2 frontend.

## Important APIs/Data Structures
- Frontend hook surface: `gm2_langhook_init`, `gm2_langhook_handle_option`, `gm2_langhook_post_options`, `gm2_langhook_parse_file`, `gm2_langhook_gimplify_expr`, and `gm2_langhook_new_dispose_storage_substitution`.
- Frontend-local structures: `named_path_s`, `lang_type`, `lang_decl`, `lang_identifier`, and `language_function`.
- Path and option helpers: `push_back_Ipath`, `add_default_include_paths`, `lookup_cpp_default`, `assign_flibs`, and `gm2_parse_input_files`.

## Control Flow
The file is organized around GCC language hooks. Early hooks initialize options and default floating semantics, option handlers translate GCC CLI flags into `M2Options` state, include-path builders derive dialect-specific search paths, parsing hooks hand control to the Modula-2 parser, and genericization/gimplification hooks adapt frontend trees into GCC middle-end form. The bottom of the file wires those functions into `lang_hooks`.

## Dependencies
Direct textual dependencies come from: gm2-gcc/gcc-consolidation.h, langhooks-def.h, tree-pass.h, toplev.h, debug.h, opts.h, gm2-lang.h, m2block.h, dynamicstrings.h, m2options.h.

## Integration Points
The file is part of the GCC frontend side of GNU Modula-2 and integrates with GCC trees, gimple, diagnostics, option decoding, and garbage-collected GTY metadata. Other frontend passes consume these entry points while constructing trees, gimple, diagnostics, and parser/runtime metadata.

## Risks
Option handling and include-path construction are easy places for frontend/driver drift. Because this file sits on GCC hook boundaries, small semantic mistakes can produce hard-to-debug parser or middle-end behavior changes.

## Test/Build Signals
Build signals come from successful integration into the GCC frontend: the files include GCC internal headers, use GTY/GC-managed containers or `lang_hooks`, and therefore must compile inside the full GCC build. No standalone tests are visible in the file, so confidence comes from frontend compilation and regression suites that exercise parsing, lowering, and diagnostics.
