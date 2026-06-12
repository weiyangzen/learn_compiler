# Research: sources/gcc/libffi/acinclude.m4

## Purpose
`acinclude.m4` contains libffi-specific Autoconf macro definitions that extend the generic aclocal environment. Its main roles are to encode platform policy around `mmap`, normalize `--enable-*` option handling, probe linker capabilities relevant to GCC/libffi, and decide whether shared-library symbol versioning should be enabled.

## Important APIs/Data Structures
- `AC_FUNC_MMAP_BLACKLIST` is a custom Autoconf macro that caches three feature decisions: `ac_cv_func_mmap_file`, `ac_cv_func_mmap_dev_zero`, and `ac_cv_func_mmap_anon`, then emits `HAVE_MMAP_*` preprocessor defines when supported (`sources/gcc/libffi/acinclude.m4:3-92`).
- `LIBFFI_ENABLE` is an `m4_define` helper that wraps `AC_ARG_ENABLE`, auto-generates help text, validates either `yes|no`, an explicit permit-list, or a caller-supplied shell handler, and stores the result in `enable_<feature>` (`sources/gcc/libffi/acinclude.m4:98-130`).
- `LIBFFI_CHECK_LINKER_FEATURES` probes linker identity and version using `LT_PATH_LD`, `AC_PROG_AWK`, `$LD --version`, `grep`, `sed`, and `awk`, then exports `SECTION_LDFLAGS` and `OPT_LDFLAGS` via `AC_SUBST` (`sources/gcc/libffi/acinclude.m4:149-239`).
- `LIBFFI_ENABLE_SYMVERS` builds on the previous macro to derive `enable_symvers`, define `LIBFFI_GNU_SYMBOL_VERSIONING`, and emit three Automake conditionals: `LIBFFI_BUILD_VERSIONED_SHLIB`, `_GNU`, and `_SUN` (`sources/gcc/libffi/acinclude.m4:255-383`).

## Control Flow
- `AC_FUNC_MMAP_BLACKLIST` first checks for `sys/mman.h` and `mmap`; if either is absent it forces all mmap capability cache entries to `no` (`sources/gcc/libffi/acinclude.m4:5-13`).
- If `mmap` exists, the macro uses host OS case statements and a compile test for `MAP_ANON`/`MAP_ANONYMOUS` to separately decide file-backed mapping, `/dev/zero` mapping, and anonymous mapping support (`sources/gcc/libffi/acinclude.m4:14-77`).
- After cache values are decided, the macro conditionally emits `AC_DEFINE` entries, pushing the platform policy into generated headers (`sources/gcc/libffi/acinclude.m4:80-91`).
- `LIBFFI_CHECK_LINKER_FEATURES` normalizes whether libtool recorded GNU ld usage, detects gold/lld/mold variants, parses a numeric linker version, and then selectively tests `-Wl,--gc-sections` with an `AC_RUN_IFELSE` C++ snippet before appending `-Wl,-O1` for GNU ld (`sources/gcc/libffi/acinclude.m4:149-239`).
- `LIBFFI_ENABLE_SYMVERS` begins by parsing `--enable-symvers`, requires linker-feature results, converts a generic `yes` into `gnu`, `sun`, or `no`, rejects `sun` on non-Solaris, verifies that shared `libgcc_s` is linkable, and finally chooses whether symbol versioning remains enabled (`sources/gcc/libffi/acinclude.m4:255-373`).
- The macro ends by exporting compile-time and Automake-visible decisions that later shape `Makefile.in` linker flags and version-script targets (`sources/gcc/libffi/acinclude.m4:374-383`).

## Dependencies
- The file depends on standard Autoconf and M4 primitives such as `AC_DEFUN`, `AC_CHECK_HEADER`, `AC_CACHE_CHECK`, `AC_COMPILE_IFELSE`, `AC_RUN_IFELSE`, `AC_LINK_IFELSE`, `AC_DEFINE`, `AC_SUBST`, `AM_CONDITIONAL`, and `AS_HELP_STRING`.
- `LIBFFI_CHECK_LINKER_FEATURES` requires libtool’s `LT_PATH_LD` and a working `awk`, plus shell utilities `grep` and `sed`, making it sensitive to the broader GNU build-tool environment (`sources/gcc/libffi/acinclude.m4:155-156`, `sources/gcc/libffi/acinclude.m4:176-192`).
- `LIBFFI_ENABLE_SYMVERS` depends on compiler and linker behavior external to libffi, including `CC`, `LD`, shared `libgcc_s`, and target OS naming conventions (`sources/gcc/libffi/acinclude.m4:266-281`, `sources/gcc/libffi/acinclude.m4:301-372`).

## Integration Points
- `aclocal.m4` includes this file at the end, so these macros become part of the generated configure-time macro universe for libffi (`sources/gcc/libffi/aclocal.m4:1206`).
- The Automake conditionals emitted here directly control `Makefile.in` substitutions such as `LIBFFI_BUILD_VERSIONED_SHLIB_*`, which then choose `libffi.map`, `libffi.map-sun`, or no version script at all (`sources/gcc/libffi/acinclude.m4:379-381`; `sources/gcc/libffi/Makefile.in:606-611`).
- `AC_DEFINE` results from `AC_FUNC_MMAP_BLACKLIST` flow into `fficonfig.h` generation, affecting C compilation paths that depend on anonymous executable or file-backed memory support.
- `SECTION_LDFLAGS` and `OPT_LDFLAGS` are exported with `AC_SUBST`, so they can be consumed by the generated makefiles and any downstream GCC/libffi link recipes (`sources/gcc/libffi/acinclude.m4:237-238`).

## Risks
- The mmap support policy is mostly blacklist-driven rather than runtime-probed, so uncommon or newly fixed platforms can be conservatively misclassified until the case lists are updated (`sources/gcc/libffi/acinclude.m4:16-45`, `sources/gcc/libffi/acinclude.m4:64-76`).
- The linker feature test for `--gc-sections` uses `AC_RUN_IFELSE`; during cross-compilation, the fallback path treats the feature as available, which can overstate support on non-runnable targets (`sources/gcc/libffi/acinclude.m4:211-229`).
- Symbol versioning logic mixes linker identity, linker version parsing, OS checks, and shared `libgcc_s` availability. Any false positive in those probes can convert into hard-to-debug link failures later (`sources/gcc/libffi/acinclude.m4:301-372`).
- Comments indicate known historical fragility in the `--gc-sections` test and behavior, which is a direct signal that this area encodes workaround policy rather than a clean capability contract (`sources/gcc/libffi/acinclude.m4:205-210`).

## Test/Build Signals
- Configure logs should show cache checks for mmap behavior, linker type/version, `--gc-sections`, shared `libgcc`, and final symbol-versioning status via `AC_MSG_*` output (`sources/gcc/libffi/acinclude.m4:14-15`, `sources/gcc/libffi/acinclude.m4:27-28`, `sources/gcc/libffi/acinclude.m4:47`, `sources/gcc/libffi/acinclude.m4:211`, `sources/gcc/libffi/acinclude.m4:303`, `sources/gcc/libffi/acinclude.m4:382`).
- Generated headers should define `HAVE_MMAP_FILE`, `HAVE_MMAP_DEV_ZERO`, and/or `HAVE_MMAP_ANON` only when the corresponding cache entries resolve to `yes` (`sources/gcc/libffi/acinclude.m4:80-91`).
- Generated `Makefile` content should reflect `SECTION_LDFLAGS`, `OPT_LDFLAGS`, and the `LIBFFI_BUILD_VERSIONED_SHLIB*` conditionals through substituted linker flags and dependencies.
