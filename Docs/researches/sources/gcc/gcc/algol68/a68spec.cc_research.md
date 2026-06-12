# Research: sources/gcc/gcc/algol68/a68spec.cc

## Purpose
This file implements the Algol 68 language driver's command-line rewriting and pre-link behavior inside GCC. Its main job is to decide when and how `libga68` should be linked and to inject the corresponding options into the driver's decoded option stream.

## Important APIs/data structures
- `enum libga68_link_mode { LIBGA68_NOLINK, LIBGA68_STATIC, LIBGA68_DYNAMIC }`
- File-scope state `static enum libga68_link_mode libga68_link`
- Bit flags used while scanning options: `LANGSPEC`, `WITHLIBC`, `SKIPOPT`
- `lang_specific_driver(struct cl_decoded_option **, unsigned int *, int *)`: main GCC driver hook for option rewriting.
- `lang_specific_pre_link(void)`: pre-link hook that includes `libga68.spec` when linking is enabled.
- `lang_specific_extra_outfiles`: GCC driver contract variable.

## Control flow
- `lang_specific_driver` scans the incoming decoded options once to determine whether linking is disabled (`-c`, `-E`, `-S`, `-fsyntax-only`, dependency-generation modes), whether static/shared libga68 was requested, whether `-static` or `-static-libgcc` was seen, and whether `-lc` appears.
- It then allocates a replacement decoded-option array, copies arguments over while optionally suppressing some (`SKIPOPT`) and delaying `-lc`, and finally appends `-shared-libgcc` and `-lga68` plus linker static/dynamic wrappers when appropriate.
- `lang_specific_pre_link` performs a simpler final action: it asks GCC to process `libga68.spec` unless linking was disabled.

## Dependencies
- Includes GCC driver headers such as `gcc.h`, `tm.h`, `opts.h`, and `opt-suggestions.h`.
- Uses GCC driver utilities/macros including `generate_option`, `do_spec`, `XCNEWVEC`, and `XNEWVEC`.
- Depends on option enums from `options.h`, including Algol-68-specific `OPT_static_libga68` and `OPT_shared_libga68`.

## Integration points
- This file plugs directly into GCC's language-driver hooks rather than the Algol 68 parser.
- It governs how user-facing `gcc` invocations for `.a68` sources automatically acquire runtime library linkage.
- Interaction with `libga68.spec` means it also coordinates with spec-file based link customization outside this translation unit.

## Risks
- Option rewriting is order-sensitive. The logic that moves `-lc`, suppresses options, and wraps static/dynamic linker flags must stay aligned with GCC driver expectations.
- `LANGSPEC` is defined but not used in the current code, which suggests either leftover design intent or missing handling.
- The file relies on target support for `HAVE_LD_STATIC_DYNAMIC`; behavior differs depending on that build-time capability.
- Because `libga68_link` is static file state, assumptions about one-shot driver invocation matter.

## Test/build signals
- Build signals include successful compilation against GCC driver internals and correct option-enum availability.
- Practical verification should cover compile-only modes, default linking, `-static`, `-static-libga68`, `-shared-libga68`, explicit `-lc`, and targets with or without `HAVE_LD_STATIC_DYNAMIC`.
- The absence of parser dependencies means failures here would appear as driver/link-line regressions rather than front-end parse errors.
