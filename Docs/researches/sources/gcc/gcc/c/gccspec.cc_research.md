# Research: sources/gcc/gcc/c/gccspec.cc

## Purpose

`gccspec.cc` provides the C front end's driver-specific option filtering hooks for the GCC driver. Its main job is to inspect decoded command-line options before the generic driver finishes processing them and, on eligible builds, inject `-shared-libgcc` automatically when compiling Objective-C source files that imply use of the GNU runtime path. The file also supplies the required language hook stubs for pre-link handling, but C does not use them.

## Important APIs and Data Structures

- `lang_specific_driver(struct cl_decoded_option **, unsigned int *, int *)`: the only substantive entry point. It scans driver options and may replace the option vector with an expanded copy.
- `struct cl_decoded_option`: GCC driver's decoded option record. The code inspects `opt_index` and `arg` fields rather than re-parsing raw argv strings.
- `generate_option(...)`: appends a synthesized `OPT_shared_libgcc` option into the rebuilt vector.
- `XNEWVEC`: allocates the replacement option array when an injected option is needed.
- `lang_specific_pre_link()` and `lang_specific_extra_outfiles`: required language hook symbols, both effectively no-ops for C.

The file also depends on enumerated option ids such as `OPT_static_libgcc`, `OPT_static`, `OPT_SPECIAL_input_file`, and `OPT_shared_libgcc`, which come from GCC's option machinery.

## Control Flow

`lang_specific_driver` is compiled only when `ENABLE_SHARED_LIBGCC` is set and `NEXT_OBJC_RUNTIME` is not the default runtime. In that configuration it:

1. Reads the incoming decoded option array and count.
2. Scans options from index 1 onward.
3. Exits early without changes if either `-static-libgcc` or `-static` is present, because those explicitly disable the shared-libgcc behavior.
4. For each `OPT_SPECIAL_input_file`, checks whether the filename ends in `.m` or `.mi`.
5. If any such source file is found, allocates a new option array, copies the original entries, appends a synthesized `-shared-libgcc`, and updates the caller's option pointer and count.
6. If no qualifying file is found, leaves the original option vector untouched.

`lang_specific_pre_link` always returns success and `lang_specific_extra_outfiles` remains zero, confirming there is no C-specific pre-link side channel in this file.

## Dependencies

The file has narrow dependencies compared with most GCC sources:

- Driver/config headers: `config.h`, `system.h`, `coretypes.h`, `tm.h`, `opts.h`
- GCC option-generation utilities and option id enums
- Compile-time feature macros `ENABLE_SHARED_LIBGCC` and `NEXT_OBJC_RUNTIME`

It does not depend on parser, middle-end, or RTL infrastructure; this is driver-layer code only.

## Integration Points

- GCC driver startup calls `lang_specific_driver` as the language-specific pre-processing hook for decoded options.
- The logic integrates with Objective-C runtime selection indirectly through filename-based detection and the surrounding spec machinery referenced in the file comment.
- The generated `OPT_shared_libgcc` option feeds back into normal driver option handling instead of bypassing the established option pipeline.
- The `lang_specific_pre_link` and `lang_specific_extra_outfiles` symbols satisfy the driver contract expected from front ends even though C itself does not use those hooks.

## Risks

- The detection heuristic is filename-based and limited to `.m` and `.mi`; it does not infer Objective-C from language flags alone.
- The code returns immediately on `-static` or `-static-libgcc`, so option ordering does not matter, but any future interaction with more specialized linkage flags would need to preserve that precedence.
- When an injected option is needed, the function allocates a new option array and does not free the original one here; that assumes GCC driver ownership conventions remain unchanged.
- The feature is entirely compiled out for unsupported runtime/build configurations, so behavior differences across toolchain builds are expected.

## Test/Build Signals

- The main behavioral signal is whether Objective-C input files cause `-shared-libgcc` to appear in the driver's effective option stream on builds with `ENABLE_SHARED_LIBGCC` and without NeXT runtime defaults.
- Negative tests should cover `-static` and `-static-libgcc`, which must suppress injection.
- Mixed input lists matter: any qualifying `.m` or `.mi` file enables injection for the invocation.
- Build-time configuration is itself a signal: on targets where the preprocessor guard is false, `lang_specific_driver` is effectively a stub and should leave options unchanged.
