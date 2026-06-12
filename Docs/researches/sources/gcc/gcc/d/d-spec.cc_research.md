# Research: sources/gcc/gcc/d/d-spec.cc

## Purpose
This file implements the D front end's driver-side argument rewriting. It decides when the GCC driver should treat inputs as D sources, force a single compiler invocation, inject `libgphobos` or `libstdc++`, and include `libgphobos.spec` before linking.

## Important APIs/data structures
- `lang_specific_driver(...)`: main entry point for option scanning and command-line reconstruction.
- `lang_specific_pre_link()`: loads `libgphobos.spec` when runtime support or start files are needed.
- `enum phobos_action`: tracks whether the runtime should be omitted, linked normally, or forced static/shared.
- Per-argument bit flags `DSOURCE`, `WITHLIBCXX`, and `SKIPOPT`: annotate decoded options during the first scan.
- Driver helpers from GCC such as `generate_option`, `do_spec`, `lbasename`, and `cl_decoded_option`.

## Control flow
The file performs a two-pass rewrite. The first pass scans `decoded_options` and derives state such as profiling, debug mode, static linking, whether any `.d` or C++ sources were seen, and whether `-fonly=` should filter inputs. The second pass rebuilds `new_decoded_options`, skipping internalized flags, preserving one explicit `-lstdc++` when present, and optionally appending filtered D sources after a synthetic `-fonly=` option. A final phase injects `-o`, runtime libraries, `-shared-libgcc`, and static/dynamic linker toggles depending on the accumulated state.

## Dependencies
- GCC driver/runtime headers: `gcc.h`, `opts.h`, `tm.h`, `opt-suggestions.h`.
- Target macros such as `TARGET_EXECUTABLE_SUFFIX`, `HAVE_LD_STATIC_DYNAMIC`, and `ENABLE_SHARED_LIBGCC`.
- Linker option constants such as `LD_STATIC_OPTION` and `LD_DYNAMIC_OPTION`.

## Integration points
- Couples the D front end to the GCC driver contract through `lang_specific_driver` and `lang_specific_pre_link`.
- Controls whether the D runtime (`gphobos`) and C++ runtime (`stdc++`) are linked for mixed-language compilations.
- The `-fonly=` handling is important for compiling multiple D inputs in a single driver invocation.

## Risks
- The option scan is order-sensitive and mixes policy for D, C++, and linker flags; small changes can silently alter final link lines.
- `-fonly=` path matching is suffix-based and normalizes missing `.d`, so unusual filenames may be filtered unexpectedly.
- Runtime selection (`defaultlib`, `debuglib`, static/shared) can diverge from user intent if a new option is introduced without updating this switch.

## Test/build signals
- Primary signal is successful D driver invocation and correct final link behavior, especially for mixed D/C++ inputs and `-c`/`-S`/`-fsyntax-only` modes.
- Regressions would show up as missing `gphobos`, duplicate `stdc++`, wrong output naming, or pre-link failures when `libgphobos.spec` is expected.
