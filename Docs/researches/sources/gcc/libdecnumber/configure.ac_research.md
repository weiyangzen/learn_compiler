# Research: sources/gcc/libdecnumber/configure.ac

## Purpose
This Autoconf input file defines the authoritative configuration policy for `libdecnumber`. It declares required tools, compiler warning policy, header/type probes, target-dependent decimal floating-point defaults, host code generation flags, and the final outputs that the generated `configure` script must produce (`sources/gcc/libdecnumber/configure.ac:22-25`, `sources/gcc/libdecnumber/configure.ac:27-60`, `sources/gcc/libdecnumber/configure.ac:78-138`).

## Important APIs/Data Structures
- Core Autoconf entry macros define the package and source roots: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_MACRO_DIR`, and `AC_CONFIG_AUX_DIR` (`sources/gcc/libdecnumber/configure.ac:22-25`).
- Tool and compiler setup rely on `AC_PROG_CC`, `AC_PROG_RANLIB`, `AC_CHECK_TOOL`, and GCC-specific warning macros such as `ACX_PROG_CC_WARNING_OPTS`, `ACX_PROG_CC_WARNING_ALMOST_PEDANTIC`, and `ACX_PROG_CC_WARNINGS_ARE_ERRORS` (`sources/gcc/libdecnumber/configure.ac:28-36`, `sources/gcc/libdecnumber/configure.ac:41-50`).
- Configuration state is carried through substituted variables including `MAINT`, `enable_decimal_float`, `ADDITIONAL_OBJS`, `PICFLAG`, and `CET_HOST_FLAGS`, all emitted via `AC_SUBST` for downstream makefile expansion (`sources/gcc/libdecnumber/configure.ac:69-75`, `sources/gcc/libdecnumber/configure.ac:84-96`, `sources/gcc/libdecnumber/configure.ac:112-131`).

## Control Flow
The file first establishes package metadata and tool discovery, then configures warning flags and `-fno-lto` support before moving to header/type probes (`sources/gcc/libdecnumber/configure.ac:22-60`). It next handles maintainer mode, converting `--enable-maintainer-mode` into a `MAINT` substitution used by generated build rules (`sources/gcc/libdecnumber/configure.ac:65-75`).

After canonicalizing the target, the script computes decimal floating-point policy through `GCC_AC_ENABLE_DECIMAL_FLOAT([$target])`, normalizes the chosen mode into `enable_decimal_float`, and adds `$(bid_OBJS)` only when BID encoding is active (`sources/gcc/libdecnumber/configure.ac:76-96`). It then probes endianness, processes `--enable-host-shared` and `--enable-host-pie` into `PICFLAG`, conditionally preserves CET flags only when JIT is enabled, and finally declares `config.h` and `Makefile` as outputs (`sources/gcc/libdecnumber/configure.ac:98-138`).

## Dependencies
- Depends on GCC-local M4 macros from `../config`, especially `ACX_*` warning helpers, `GCC_HEADER_STDINT`, `GCC_AC_ENABLE_DECIMAL_FLOAT`, and `GCC_CET_HOST_FLAGS` (`sources/gcc/libdecnumber/configure.ac:24`, `sources/gcc/libdecnumber/configure.ac:41-50`, `sources/gcc/libdecnumber/configure.ac:54`, `sources/gcc/libdecnumber/configure.ac:82`, `sources/gcc/libdecnumber/configure.ac:123`).
- Requires auxiliary Autoconf support files from the parent directory via `AC_CONFIG_AUX_DIR(..)`, notably the `missing` script referenced for fallback tool definitions (`sources/gcc/libdecnumber/configure.ac:25`, `sources/gcc/libdecnumber/configure.ac:33-36`).
- Assumes downstream templates `config.in` and `Makefile.in` exist and that `decNumber.h` is present as the source-directory anchor (`sources/gcc/libdecnumber/configure.ac:23`, `sources/gcc/libdecnumber/configure.ac:136-137`).

## Integration Points
- The generated `config.h` provides compile-time feature macros consumed by C sources in `libdecnumber` and by wrapper headers such as `dconfig.h` (`sources/gcc/libdecnumber/configure.ac:98`, `sources/gcc/libdecnumber/configure.ac:136`).
- `enable_decimal_float` and `ADDITIONAL_OBJS` influence which decimal encoding implementation is linked, so this file directly shapes the boundary between generic decNumber code and BID-specific object sets (`sources/gcc/libdecnumber/configure.ac:84-96`).
- `PICFLAG` and `CET_HOST_FLAGS` propagate into make rules for host-side compilation, tying this package’s build behavior to GCC-wide host security and relocation policies (`sources/gcc/libdecnumber/configure.ac:100-131`).

## Risks
- The comment explicitly warns that decimal-float defaults must stay synchronized with the GCC directory’s copy of the same policy; divergence would create package-level mismatches that are difficult to diagnose (`sources/gcc/libdecnumber/configure.ac:78-80`).
- `ACX_PROG_CC_WARNINGS_ARE_ERRORS([manual])` keeps warnings-as-errors under manual control because existing warnings remain; tightening that policy without cleanup can convert harmless compiler drift into build failures (`sources/gcc/libdecnumber/configure.ac:48-50`).
- `PICFLAG` preference is ordered so `--enable-host-shared` wins over `--enable-host-pie`; if both are passed, the later intent is ignored rather than diagnosed (`sources/gcc/libdecnumber/configure.ac:112-120`).
- CET flags are blanked unless `enable_languages` contains `jit`, so package behavior depends on outer GCC configure context that is not defined locally in this file (`sources/gcc/libdecnumber/configure.ac:122-130`).

## Test/Build Signals
- A successful `autoconf` regeneration should convert this file into a `configure` script that performs all listed probes and outputs `config.h` plus `Makefile` (`sources/gcc/libdecnumber/configure.ac:1-2`, `sources/gcc/libdecnumber/configure.ac:136-138`).
- During `configure` execution, observable signals derived from this file include the “checking for decimal floating point” message, tool/header/type checks, and the computed `PICFLAG`/CET substitutions (`sources/gcc/libdecnumber/configure.ac:52-60`, `sources/gcc/libdecnumber/configure.ac:80-95`, `sources/gcc/libdecnumber/configure.ac:112-131`).
- `stamp-h1` generation on `config.h` updates is an explicit build-system signal that header regeneration occurred (`sources/gcc/libdecnumber/configure.ac:136`).
