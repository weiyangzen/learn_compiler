# Research: sources/bison/data/skeletons/glr.cc

## Purpose
`glr.cc` is the C++ GLR skeleton wrapper. Rather than reimplement the GLR algorithm in C++, it builds a C++ parser class interface around `glr.c`, remaps names and types, and injects C++-specific declarations, error handling, and debug behavior so the resulting API matches Bison's other C++ skeletons.

## Important APIs/Data Structures
- Mode and include setup: `b4_pure_flag`, inclusion of `c++.m4`, and optional inclusion of `location.cc`.
- Parse-parameter wrappers: `b4_parse_param_orig` and `b4_parse_param_wrap`.
- C++ overrides for C runtime hooks: `b4_yy_symbol_print_define`, `b4_initial_action`, and `b4_glr_cc_pre_epilogue`.
- Bridging macros: `b4_define_symbol_kind`, `b4_glr_cc_setup`, `b4_undef_symbol_kind`, and `b4_glr_cc_cleanup`.
- Shared C++ declarations: `b4_shared_declarations`, which emits the parser class, debug API, and error interface.
- Final backend inclusion: `m4_include(b4_skeletonsdir/[glr.c])` with parse parameters temporarily rebound to include the parser object.

## Control Flow
- The file starts by forcing a pure interface and loading the normal C++ support layer.
- It saves the original parse parameters, then defines a wrapped parse-parameter list that prepends the parser object reference needed by the C backend.
- It overrides symbol-printing and error-reporting hooks so `glr.c` delegates to C++ member functions instead of standalone C helpers.
- `b4_glr_cc_pre_epilogue` emits constructor, destructor, `parse`, `operator()`, debug-stream, and debug-level member implementations in the selected namespace.
- `b4_glr_cc_setup` then remaps C-facing token names, symbol-kind constants, `YYSTYPE`, `YYLTYPE`, and diagnostics so the included `glr.c` compiles as C++ against the generated class types.
- After optional header emission, it temporarily redefines `b4_parse_param` to the wrapped form, includes `glr.c`, and restores the original parameter binding.

## Dependencies
- `c++.m4` for core C++ parser-class generation.
- `glr.c` as the actual GLR algorithm implementation.
- Optional location support from `location.cc`.
- The shared grammar metadata and `%define` configuration consumed by both C and C++ skeleton layers.

## Integration Points
- Selected by `c++-skel.m4` when GLR or nondeterministic parsing is requested for C++.
- Aligns the GLR C++ interface with the shape of `lalr1.cc`, which lets Bison switch parser algorithms without changing the external C++ API much.
- Bridges C debug, error, and symbol-handling callbacks into virtual or member-based C++ interfaces.
- Shares token and symbol-kind numbering with the C backend by generating `#define` mappings.

## Risks
- The file relies on heavy macro indirection and quote manipulation around parse parameters; this is an obvious maintenance hazard.
- It compiles C-oriented code as C++, so portability shims and warning suppressions must stay accurate across compilers.
- The location note at the top documents a real semantic constraint: constructor-heavy location types cannot be used the same way they are in `lalr1.cc`.
- Any divergence between C++ declarations here and the expectations inside `glr.c` can produce subtle compile or runtime breakage.

## Test/Build Signals
- C++ GLR parser tests are the direct coverage path.
- Builds with and without exceptions, with debug tracing enabled, and with locations enabled are especially relevant because this wrapper customizes all three.
- Failures in symbol-kind mapping or wrapped parse parameters usually surface as compile-time type errors when `glr.c` is included.
