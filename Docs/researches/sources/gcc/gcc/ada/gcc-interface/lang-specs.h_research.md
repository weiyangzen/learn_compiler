# Research: sources/gcc/gcc/ada/gcc-interface/lang-specs.h

## Purpose

`lang-specs.h` contributes Ada-specific driver specifications to GCC's language-driver table. It tells `gcc.cc` how to recognize Ada source suffixes and how to invoke Ada subtools such as `gnat1`, `gnat1why`, and `gnat1scil`, including option forwarding, required mode checks, dump-file naming adjustments, and platform-conditional RTS handling.

## Important APIs/data structures

- `ADA_DUMPS_OPTIONS`
  A macro wrapper around `DUMPS_OPTIONS` that remaps non-`.adb` and non-`.ads` dump filenames to use `.ada`. This keeps dump naming coherent for Ada sources and Ada-like driver flows.
- `default_compilers` contribution entries:
  - `{".ads", "@ada", ...}` and `{".adb", "@ada", ...}` classify Ada spec and body files.
  - `{"@ada", "...spec string..."}` defines the full command-line recipe for normal Ada compilation.
  - `{"@adawhy", "...spec string..."}` defines the `gnat2why` path.
  - `{"@adascil", "...spec string..."}` defines the `gnat2scil` path.

The substantive data structure here is not a C struct definition but a table fragment consumed by GCC's driver machinery.

## Control flow

The driver-level flow encoded by this file is:

1. GCC sees a source file with suffix `.ads` or `.adb`.
2. Driver language resolution maps that input to the synthetic language key `@ada`.
3. The `@ada` spec validates mode constraints, notably requiring `-c` or `-S` and rejecting incompatible `-pg` plus `-fomit-frame-pointer`.
4. The driver invokes `gnat1`, forwarding include paths, warning/debug/optimization flags, GNAT-specific switches, dump options, and selected generic GCC flags.
5. If the invocation is not compile-only GNAT checking mode, the spec chains to `%(invoke_as)` for assembly.
6. Alternative keys `@adawhy` and `@adascil` run `gnat1why` or `gnat1scil` in stricter `-c`-required modes.

This file therefore encodes control flow for tool selection and argument routing rather than AST or code-generation logic.

## Dependencies

- GCC driver spec language, including `%{...}` conditionals, `%e` hard errors, `%w` output rewriting, `%i` input expansion, and `%(invoke_as)` chaining.
- `gcc.cc` integration via the `default_compilers` array.
- Ada-specific executables `gnat1`, `gnat1why`, and `gnat1scil`.
- Target-specific preprocessor conditions such as `TARGET_VXWORKS_RTP` for runtime-system-dependent `-mrtp` insertion.

## Integration points

- Connects GCC's generic front driver to the GNAT front end.
- Couples option processing in the driver to later Ada back-end handling in `misc.cc` and front-end code by forwarding flags like `-gnat*`, `-fRTS=*`, `-nostdinc`, `-nostdlib`, and dump settings.
- Exposes two nonstandard Ada-adjacent flows, Why3 generation and SCIL generation, through synthetic driver keys alongside normal Ada compilation.

## Risks

- Driver spec strings are fragile: quoting, spacing, or `%{...}` mistakes can silently misroute arguments or only fail under specific flag combinations.
- The file duplicates policy decisions about which flags are front-end-only, assembly-triggering, or output-name-affecting. If tool behavior changes elsewhere, the driver mapping can become inconsistent.
- The `.ada` dump remapping is intentionally synthetic; tools expecting original suffixes could diverge if downstream logic assumes `.ads` or `.adb`.
- Conditional target logic such as the VxWorks RTP branch can be easy to miss in testing if that target is not regularly exercised.

## Test/build signals

- Immediate build signal: the GCC driver must accept `.ads` and `.adb` and dispatch them to `gnat1`.
- Negative-path signal: the explicit `%e` checks should emit driver errors for forbidden combinations like Ada compilation without `-c`/`-S`.
- Toolchain integration signal: successful Ada, `gnat2why`, and `gnat2scil` invocations depend on these specs producing the right argv layout and output-name handling.
