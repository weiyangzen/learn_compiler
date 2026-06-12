# Research: sources/gcc/gcc/fortran/gfortranspec.cc

## Purpose

`gfortranspec.cc` implements the gfortran-specific driver argument filter.  It receives the decoded option vector that the GCC driver would otherwise use, preserves user arguments, and appends or rewrites Fortran-specific driver arguments when a final link is being performed.

The main policy is to ensure Fortran links include the runtime library sequence `-lgfortran -lm`, while avoiding library injection when linking is disabled, standard libraries are disabled, there are no inputs, or a non-Fortran `-x` language is active.  It also handles static libgfortran linking, shared libgcc selection, `--version`, and the `-fcoarray=shared` driver alias that maps to `-fcoarray=lib` plus automatic `-lcaf_shmem`.

## Important APIs and Data Structures

The file exports the driver hooks `lang_specific_driver`, `lang_specific_pre_link`, and `lang_specific_extra_outfiles`.  `lang_specific_driver` is the central API: it rewrites `struct cl_decoded_option **in_decoded_options` and `unsigned int *in_decoded_options_count` in place.  `lang_specific_pre_link` includes `libgfortran.spec` via `do_spec` when Fortran libraries are being linked.

Static globals track old and new option vectors:

- `g77_xargc` and `g77_x_decoded_options` store the incoming decoded options.
- `g77_newargc` and `g77_new_decoded_options` describe the output vector being built.
- `library` is `FORTRAN_LIBRARY` when Fortran runtime linking should happen and `NULL` when it should be suppressed.

Helper functions are:

- `strings_same`, a NULL-safe string comparison helper.
- `options_same`, a field-by-field equality check for `cl_decoded_option`.
- `append_arg`, which appends an existing decoded option and lazily allocates a new vector only once the output diverges from the input.
- `append_option`, which creates a decoded option with `generate_option` and appends it.
- `add_arg_libgfortran`, which emits `-lgfortran` and optionally wraps it in linker static/dynamic markers when supported.

Configuration macros choose library names: `MATH_LIBRARY`, `FORTRAN_LIBRARY`, `CAF_SHMEM_LIBRARY`, and `SPEC_FILE` for `libgfortran.spec`.

## Control Flow

`lang_specific_driver` begins by initializing local state: language override tracking (`saw_speclang`), detection of the sequence around `-lgfortran`/`-lm` (`saw_library`), whether math is needed, static library flags, coarray shared-library need, input and output counts, and the default `library = FORTRAN_LIBRARY`.

The first pass scans decoded options without rewriting them.  It counts input files and libraries, counts output files, disables library processing for `-nostdlib`, `-nodefaultlibs`, `-c`, `-r`, `-S`, `-fsyntax-only`, and `-E`, records `-static-libgfortran` and `-static`, notices `-fcoarray=shared`, handles `-v`, prints and exits for `--version`, and returns immediately for `--help` so generic GCC help remains authoritative.  It also rejects the dangerous case where `-o` is present but there are no input files.

If no input files or libraries were seen, `library` is cleared.  The second pass constructs the replacement option vector.  It starts by appending the program name.  For non-file and non-library options, it completes a pending `-lgfortran` with `-lm` if needed, tracks `-x` language state, rewrites `-fcoarray=shared` to `-fcoarray=lib`, and otherwise appends the original option.

For files and libraries, the driver suppresses Fortran-library sequencing while an explicit non-`none` `-x` language is active.  Otherwise, seeing `-lm` immediately after `-lgfortran` completes the sequence, seeing an explicit `-lgfortran` emits it through `add_arg_libgfortran`, and seeing any other file or library completes a pending `-lgfortran` with `-lm` before appending the current argument.

After all original options are processed, if `library` is still enabled, the driver resets language selection with `-x none` if needed, appends missing `-lgfortran` and `-lm` according to `saw_library`, and appends `-lcaf_shmem` when `-fcoarray=shared` was present.  When shared libgcc support is enabled, it also appends `-shared-libgcc` unless the output already requests static libgcc or full static linking.  In verbose mode, it prints the final driving command if the vector changed.

Finally, the function writes the new count and pointer back through the incoming parameters.  `lang_specific_pre_link` later includes `libgfortran.spec` only if `library` remains enabled.

## Dependencies

This file includes GCC driver and option infrastructure headers: `config.h`, `system.h`, `coretypes.h`, `opt-suggestions.h`, `gcc.h`, `opts.h`, `tm.h`, and `intl.h`.  It relies on decoded option types, option indices such as `OPT_l`, `OPT_o`, `OPT_x`, `OPT_fcoarray_`, `OPT_static_libgfortran`, and `OPT_SPECIAL_input_file`, plus helpers such as `generate_option`, `do_spec`, `fatal_error`, `XNEWVEC`, `input_location`, and localized output through `_`.

Compile-time feature macros affect behavior: `HAVE_LD_STATIC_DYNAMIC` enables static/dynamic linker marker handling around libgfortran, and `ENABLE_SHARED_LIBGCC` enables automatic `-shared-libgcc` insertion during Fortran links.

## Integration Points

The file integrates with the GCC driver as a language-specific spec hook.  The driver calls `lang_specific_driver` before invoking compilation/linking phases and calls `lang_specific_pre_link` before link processing.  The output remains a decoded GCC option vector rather than raw strings, so later driver stages can treat inserted options like normal command-line options.

The library integration point is `libgfortran.spec`, included through `do_spec` in `lang_specific_pre_link`.  Link-line integration is controlled by `FORTRAN_LIBRARY`, `MATH_LIBRARY`, and `CAF_SHMEM_LIBRARY`, while coarray integration maps user-facing `-fcoarray=shared` to the internal library implementation option and link dependency.

The user-facing integration points are observable command-line behavior: `gfortran` should behave like `gcc` for most arguments, but add Fortran runtime libraries for link commands, print GNU Fortran version text for `--version`, delegate help handling to the generic driver, and show rewritten arguments under `-v`.

## Risks

Argument-order behavior is the main risk.  The code deliberately preserves the order of user files and libraries while ensuring `-lgfortran -lm` appears in the needed sequence.  Small mistakes in `saw_library`, `saw_speclang`, or final append logic can change link resolution, especially for static links and user-specified library order.

Suppressing library injection is also sensitive.  Options that disable linking or standard libraries must clear `library`; missing one would add unwanted libraries to compile-only or custom-link commands, while clearing it too broadly would produce missing runtime symbols.

The lazy output-vector optimization in `append_arg` depends on exact `cl_decoded_option` equality.  If decoded option fields evolve, `options_same` may need updates; otherwise the function could reuse or allocate vectors incorrectly.  The fixed growth formula also assumes inserted options stay within the overallocated size.

Feature-macro branches can hide platform-specific problems.  Static libgfortran wrapping only occurs with `HAVE_LD_STATIC_DYNAMIC`, and shared libgcc insertion only occurs with `ENABLE_SHARED_LIBGCC`.  Coarray shared mode depends on the `GFC_FCOARRAY_SHARED` and `GFC_FCOARRAY_LIB` option values matching the driver option table.

## Test and Build Signals

Build signals include successful compilation against the GCC driver option tables and availability of option indices, decoded option fields, and driver helper APIs.  A mismatch in option names or coarray enum values should fail at compile time.

Behavioral tests should inspect driver output under `-v` or equivalent dry-run modes for representative commands: plain Fortran linking appends `-lgfortran -lm`; compile-only and preprocessing commands do not; `-nostdlib` and `-nodefaultlibs` suppress runtime injection; explicit `-lgfortran` is normalized with `-lm`; `-static-libgfortran` uses static wrapping when supported; `-static` avoids redundant static wrapping; `-fcoarray=shared` rewrites to `-fcoarray=lib` and links `-lcaf_shmem`; `--help` is delegated; and `--version` prints GNU Fortran version text and exits.
