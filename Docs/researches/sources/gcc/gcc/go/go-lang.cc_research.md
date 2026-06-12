# Research: sources/gcc/gcc/go/go-lang.cc

## Purpose
This file is the GCC language-hook implementation for gccgo. It registers the Go frontend with GCC's generic driver/middle-end infrastructure, initializes frontend state, handles Go-specific options, configures compilation defaults, bridges type queries back to GCC types, and supplies Go-specific gimplify and exception-handling hooks.

## Important APIs/Data Structures
- Empty language payload types: `lang_type`, `lang_decl`, `lang_identifier`, `lang_tree_node`, `language_function`.
- Startup and option hooks: `go_langhook_init`, `go_langhook_option_lang_mask`, `go_langhook_init_options_struct`, `go_langhook_handle_option`, `go_langhook_post_options`, `go_langhook_parse_file`.
- Type hooks: `go_langhook_type_for_size`, `go_langhook_type_for_mode`, and global `convert`.
- Binding/decl hooks: `go_langhook_builtin_function`, `go_langhook_global_bindings_p`, `go_langhook_pushdecl`, `go_langhook_getdecls`.
- Lowering and EH hooks: `go_langhook_gimplify_expr`, `go_langhook_eh_personality`, `go_get_sarif_source_language`.
- GC anchoring helper `go_preserve_from_gc` and identifier localization helper `go_localize_identifier`.
- Final `lang_hooks` table installation via `LANG_HOOKS_*` macros.

## Control Flow
Initialization begins in `go_langhook_init`: build common tree nodes, assemble `go_create_gogo_args`, request a `Linemap` and `Backend` from `go-gcc.h`, call `go_create_gogo`, build builtin nodes, widen MPFR exponent defaults, and enable exception cleanup handling. Option parsing accumulates Go-specific include/search and package metadata, while `post_options` finalizes search paths and normalizes backend options such as excess precision, sibling calls, partial inlining, ICF, debug format defaults, and split-stack behavior. `parse_file` hands input filenames to the Go frontend proper and then emits globals. During lowering, `go_langhook_gimplify_expr` specifically gimplifies a call's static chain operand because GCC's generic path does not handle it. EH personality setup lazily creates and GC-preserves the `gccgo` personality decl used by libgo runtime unwinding.

## Dependencies
The file depends on core GCC language-hook infrastructure, tree/type builders, option structures, gimplification APIs from `gimplify.h`, target capability hooks, MPFR, and the Go-side interfaces declared in `go-c.h` and `go-gcc.h`.

## Integration Points
This file is the central integration point between GCC and the Go frontend proper. It consumes factories from `go-gcc.h`, invokes callbacks from `go-c.h`, uses `gimplify_expr` from `gimplify.h`, and publishes the `lang_hooks` table that lets the generic compiler driver treat Go as a first-class frontend.

## Risks
Because it sets frontend defaults and GCC hook behavior globally, mistakes here can misconfigure the entire compile: wrong debug defaults, bad stack-splitting settings, broken option handling, or malformed gimplify behavior. The explicit `gcc_unreachable()` in `go_langhook_pushdecl` also means any unexpected backend use of that hook becomes a hard failure.

## Test/Build Signals
Nearly every gccgo compile exercises this file. Good signals include option-handling tests, parsing/semantic tests, split-stack and debug-info behavior, runtime.Callers-sensitive optimizations, and exception/unwinding tests that verify the registered personality and gimplify hook behavior.
