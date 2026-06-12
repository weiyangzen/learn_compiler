# Research: sources/gcc/libatomic/acinclude.m4

## Purpose
`sources/gcc/libatomic/acinclude.m4` provides libatomic-specific Autoconf macro definitions that are consumed when generating the subproject's `configure` script. It is the key handwritten macro library for discovering supported atomic widths and operations, linker capabilities, IFUNC support, symbol versioning, and a few attribute-based portability features.

## Important APIs/Data Structures
- Fundamental helper macros are `LIBAT_DEFINE_YESNO` and `LIBAT_FORALL_MODES`.
- Type and builtin capability probes are implemented by `LIBAT_HAVE_INT_MODE`, `LIBAT_TEST_ATOMIC_INIT`, `LIBAT_TEST_ATOMIC_BUILTIN`, `LIBAT_HAVE_ATOMIC_LOADSTORE`, `LIBAT_HAVE_ATOMIC_TAS`, `LIBAT_HAVE_ATOMIC_EXCHANGE`, `LIBAT_HAVE_ATOMIC_CAS`, `LIBAT_HAVE_ATOMIC_FETCH_ADD`, and `LIBAT_HAVE_ATOMIC_FETCH_OP`.
- Target-shape probes include `LIBAT_WORDSIZE`, `LIBAT_CHECK_IFUNC`, `LIBAT_CHECK_ATTRIBUTE_DLLEXPORT`, and `LIBAT_CHECK_ATTRIBUTE_ALIAS`.
- Option/linker policy macros are `LIBAT_ENABLE`, `LIBAT_CHECK_LINKER_FEATURES`, and `LIBAT_ENABLE_SYMVERS`.
- Shared data carried between macros includes the `SIZES` accumulator, cached probe variables such as `libat_cv_have_mode_*` and `libat_cv_have_at_*`, linker-state variables like `with_gnu_ld`, `libat_ld_is_gold`, `libat_ld_is_mold`, `libat_ld_is_wild`, `libat_gnu_ld_version`, and Automake conditionals such as `LIBAT_BUILD_ASNEEDED_SOLINK` and `LIBAT_BUILD_VERSIONED_SHLIB*`.

## Control Flow
- `LIBAT_DEFINE_YESNO` converts shell `yes`/`no` results into `1`/`0` preprocessor definitions.
- `LIBAT_FORALL_MODES` is a small macro iterator across QI/HI/SI/DI/TI modes and sizes 1/2/4/8/16, letting `configure.ac` apply a probe family to each mode.
- `LIBAT_HAVE_INT_MODE` compiles a trivial mode-typed declaration to determine whether a given integer mode exists. On success it defines `HAVE_INT<size>` and appends that size to `SIZES`.
- `LIBAT_TEST_ATOMIC_INIT` decides whether later atomic builtin checks should be link tests or assembly inspection, based on `gcc_no_link` and host OS family.
- `LIBAT_TEST_ATOMIC_BUILTIN` emits a temporary test program, then either links it or compiles to assembly with `-O0 -S` and checks for unresolved `__atomic_` calls. The result is cached and reused by the operation-specific macros.
- The `LIBAT_HAVE_ATOMIC_*` probe family defines feature macros per size and emits `AH_BOTTOM` aliases such as `MAYBE_HAVE_ATOMIC_*` and, for load/store, `FAST_ATOMIC_LDST_*`.
- `LIBAT_WORDSIZE` computes the machine word size using a GCC mode-based integer type.
- `LIBAT_CHECK_IFUNC`, `LIBAT_CHECK_ATTRIBUTE_DLLEXPORT`, and `LIBAT_CHECK_ATTRIBUTE_ALIAS` perform compile/link feature tests and define the corresponding availability macros when supported.
- `LIBAT_ENABLE` is a reusable argument parser for `--enable-*` options, supporting booleans, permitted enumerations, or custom handlers.
- `LIBAT_CHECK_LINKER_FEATURES` inspects the active linker, infers linker flavor and version, detects `--as-needed`, tries `--gc-sections`, enables `-Wl,-O1` for GNU ld, and publishes Automake conditionals for later make logic.
- `LIBAT_ENABLE_SYMVERS` interprets `--enable-symvers`, chooses GNU or Sun symbol versioning when supported, checks for usable shared `libgcc_s`, gates support on linker capabilities and version thresholds, defines `LIBAT_GNU_SYMBOL_VERSIONING` when appropriate, and exports Automake conditionals describing the chosen versioning mode.
- The tail of the file includes libtool and GCC helper M4 files and adds stub definitions that keep aclocal/automake satisfied without importing an installed system `libtool.m4`.

## Dependencies
- Depends on Autoconf, M4, and GCC-specific compilation semantics such as `__attribute__((mode(...)))` and `__atomic_*` builtins.
- Requires a functioning compiler and, for some probes, a linker able to report version/help text.
- Relies on Libtool and GCC config macros included at the end of the file.
- Expects `configure.ac` to call these macros in a coherent order so that shared state like `SIZES` or `with_gnu_ld` is initialized before downstream use.

## Integration Points
- Supplies the capability macros that determine `SIZES`, IFUNC support, linker flags, and symbol-versioning conditionals later consumed by libatomic's `configure` output and `Makefile`.
- Populates `auto-config.h` through `AC_DEFINE*` and `AH_BOTTOM` calls, affecting compiled libatomic sources.
- Drives Automake conditionals such as `LIBAT_BUILD_ASNEEDED_SOLINK` and `LIBAT_BUILD_VERSIONED_SHLIB_*`, which directly control branches in `Makefile.am`.
- Interfaces with shared GCC/Libtool macro infrastructure through `sinclude`d files and exported substitutions.

## Risks
- Many probes intentionally use GCC extensions and linker-specific heuristics, so they are sensitive to toolchain changes and to non-GNU environments.
- The assembly-inspection fallback in `LIBAT_TEST_ATOMIC_BUILTIN` is subtle; optimizer or assembler-output changes can affect the inference even when semantics are unchanged.
- `LIBAT_ENABLE_SYMVERS` mixes user intent, linker support, OS heuristics, and shared-libgcc availability, creating a high-complexity branch point with many failure modes.
- Because this file feeds generated configure logic, small M4 quoting mistakes can create hard-to-debug shell-script failures far from the source of the change.

## Test/Build Signals
- Cached probe variables and `AC_CACHE_CHECK` calls show that configuration is expected to test many atomic operation families and sizes.
- The `SIZES` accumulator is the strongest build signal because it directly determines which libatomic object variants the makefiles will compile.
- `AM_CONDITIONAL` emissions for `LIBAT_BUILD_ASNEEDED_SOLINK` and symbol-versioning modes are explicit signals that downstream make behavior depends on these probe results.
- `AC_DEFINE` and `AH_BOTTOM` usage shows that successful configure runs should generate a feature-rich `auto-config.h` used by the library sources.
