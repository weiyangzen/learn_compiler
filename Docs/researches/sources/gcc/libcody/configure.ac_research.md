# Research: sources/gcc/libcody/configure.ac

## Purpose
`sources/gcc/libcody/configure.ac` is the authoritative Autoconf source for libcody’s configure step. It defines package metadata, selects compiler/linker feature checks, controls optional runtime checking, configures PIC/PIE behavior for host builds, and declares which output files (`Makefile`, `config.h`) should be generated.

## Important APIs/Data Structures
- Autoconf macros are the main API surface: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CANONICAL_HOST`, `AC_PROG_CXX`, `AC_ARG_ENABLE`, `AC_DEFINE`, `AC_SUBST`, `AC_CONFIG_HEADERS`, and `AC_OUTPUT`.
- Project-specific macros from included `config.m4` shape the build policy: `NMS_MAINTAINER_MODE`, `NMS_CXX_COMPILER`, `NMS_CXX_11`, `NMS_LINK_OPT`, and `NMS_ENABLE_EXCEPTIONS`.
- The key internal state variables are shell variables such as `is_release`, `ac_checking_flags`, `ac_checking`, `enable_host_shared`, `enable_host_pie`, `PICFLAG`, and `LD_PICFLAG`.
- `config.h` is the output data structure for preprocessor settings, including `_GNU_SOURCE`, `_FORTIFY_SOURCE`, and `NMS_CHECKING`.

## Control Flow
- The file starts by naming the package (`codylib` version `0.0`), identifying `cody.hh` as the source root marker, and loading `config.m4`.
- It canonicalizes the host and initializes C++ compilation requirements, including a C++11 check and a linker-option probe for `-Wl,--no-undefined`.
- Release detection is inferred from a neighboring GCC checkout: if `../gcc/DEV-PHASE` exists and is not `experimental`, the default checking mode becomes `release`; otherwise it defaults to `yes`.
- `AC_ARG_ENABLE(checking)` parses a comma-separated list and reduces it to a boolean `ac_checking` state that controls whether `NMS_CHECKING` is defined as `1` or `0`.
- Separate `AC_ARG_ENABLE` blocks for `host-shared` and `host-pie` compute compile-time PIC flags and link-time PIE flags, then export them with `AC_SUBST`.
- The script finishes by enabling exceptions, locating archive tools, defining header literals, registering `Makefile` for output, and calling `AC_OUTPUT`.

## Dependencies
- Requires GNU Autoconf plus the custom macro definitions pulled in through `config.m4`.
- Depends on surrounding GCC/libcody layout for release detection, specifically the presence of `../gcc/DEV-PHASE`.
- Assumes a toolchain with a usable C++ compiler, `ar`, `ranlib`, and standard configure-time shell utilities.

## Integration Points
- Generates the `configure` script consumed by builders and packaging systems.
- Produces `config.h` values used directly by libcody sources such as `internal.hh` and `fatal.cc`.
- Exports `PICFLAG`, `LD_PICFLAG`, and `configure_args` for makefile consumption.
- Aligns libcody’s checking semantics with GCC/libcpp conventions by cloning the `--enable-checking` handling model.

## Risks
- The release-detection heuristic is layout-sensitive; standalone or rearranged source trees can silently change the default checking mode.
- `--enable-checking` is intentionally permissive about unknown tokens, which preserves compatibility but makes configuration typos harder to detect.
- The linker probe for `-Wl,--no-undefined` can be non-portable across host linkers and cross-compilation setups.
- Changes here require regenerating `configure`; editing only the generated file would desynchronize the build logic.

## Test/Build Signals
- Successful `autoconf` regeneration of `configure` and `autoheader` generation of `config.h` are the primary maintenance signals.
- A correct configure run should emit `NMS_CHECKING`, `PICFLAG`, and `LD_PICFLAG` values consistent with the selected options and release mode.
- Failures in `AC_PROG_CXX`, `NMS_CXX_11`, or `NMS_LINK_OPT` indicate toolchain or portability issues before compilation begins.
- The presence of `Makefile` and populated `config.h` after `AC_OUTPUT`-driven generation confirms that the declared outputs are wired correctly.
