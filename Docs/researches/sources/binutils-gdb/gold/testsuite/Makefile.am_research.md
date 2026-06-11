# Research: sources/binutils-gdb/gold/testsuite/Makefile.am

Source group: `group-000446-26f6c0450942`
Grouped report: `Docs/researches/groups/group-000446-26f6c0450942_research.md`

## `sources/binutils-gdb/gold/testsuite/Makefile.am`
Purpose: Automake manifest for the gold testsuite. It defines unit tests plus a very large matrix of end-to-end linker tests, gated by build/host/target feature macros and organized around linker features, target-specific behavior, plugins, scripts, TLS, IFUNC, debug data, versioning, and incremental linking.

Important symbols/configuration:
- Core compile/link wrappers:
  - `COMPILE1`, `LINK1`, `CXXCOMPILE1`, `CXXLINK1` redefine automake defaults so the suite can inject `-B gcctestdir/` and disable unexpected GCC linker plugin behavior.
  - `editcc`, `editcc1`, `editcc2` rewrite command lines with `sed`; notable effects are forcing use of in-tree linker/assembler and stripping `_FORTIFY_SOURCE`, `-static-libgcc`, `-static-libstdc++` where needed.
- Global flags:
  - `AM_CFLAGS`, `AM_CXXFLAGS` include `$(MERGE_CONSTANTS_FLAG)` because some tests rely on mergeable constants behavior.
  - `OPT_NO_PLUGINS` disables compiler-driven linker plugins when supported.
  - `COMMON_TEST_C_CFLAGS = -fcommon` compensates for GCC 10’s `-fno-common` default.
  - `TLS_TEST_C_CFLAGS = -fopenmp` is enabled only under `OMP_SUPPORT`.
- Tool paths:
  - `TEST_READELF`, `TEST_OBJDUMP`, `TEST_OBJCOPY`, `TEST_CXXFILT`, `TEST_STRIP`, `TEST_AR`, `TEST_NM`, `TEST_AS` point at sibling in-tree binutils/gas tools.
- Test collection plumbing:
  - `check_SCRIPTS`, `check_PROGRAMS`, `check_DATA`, `BUILT_SOURCES`, `TESTS`.
  - `.EXPORT_ALL_VARIABLES` ensures shell-script tests can see configure/build variables.
- Major feature gates:
  - `NATIVE_OR_CROSS_LINKER`, `NATIVE_LINKER`, `GCC`, `PLUGINS`, `THREADS`, `TLS`, `IFUNC`, `HAVE_STATIC`, `DEFAULT_TARGET_*`, `TLS_GNU2_DIALECT`, `TLS_DESCRIPTORS`, `HAVE_PUBNAMES`, `HAVE_ZSTD`, `FN_PTRS_IN_SO_WITHOUT_PIC`, `MCMODEL_MEDIUM`.
- Representative test families:
  - gold internals: `object_unittest`, `binary_unittest`, `leb128_unittest`, `overflow_unittest`.
  - GC/ICF/layout: `gc_*`, `icf_*`, `final_layout`, `text_section_grouping`, `section_sorting_name`.
  - output form variants: static/shared/PIE/PIC/relocatable/common/weak/copy-reloc/TLS/versioning.
  - plugin coverage: many `plugin_test_*` rules plus helper `.syms` files synthesized with `readelf`.
  - target-specific linker relax/reloc tests: x86/x32/i386 mov-to-lea, ARM veneers/workarounds/attributes, AArch64 reloc/TLSDESC, S390 split-stack.
  - script semantics: `script_test_*`, `memory_test*`, `dynamic_list*`, `justsyms*`.
  - debug data: compressed debug sections, `--detect-odr-violations`, `--gdb-index`, DWP tests.
  - incremental linking: `incremental_test*`, mostly x86_64-only.

Dependencies visible here:
- Depends heavily on built gold artifacts: `../ld-new`, `../libgold.a`, `../dwp`.
- Pulls sibling toolchain outputs from binutils and gas.
- Links unit tests against `../../libiberty/libiberty.a`, optional `$(LIBINTL)`, `$(LIBDL)`, `$(THREADLIBS)`, `$(ZLIB)`, `$(ZSTD_LIBS)`, `$(JANSSON_LIBS)`.
- Many tests depend on source-side linker scripts (`*.t`, `*.script`), assembly sources, and generated helper files (`*.syms`, `.stdout`, `.err`, `.map`, generated headers).

Integration role:
- This file is the executable spec for gold’s regression surface.
- It validates both generic linker behaviors and architecture-specific backend promises exposed through interfaces like `Target`.
- The configure-condition blocks show which features are considered optional vs required on each host/target combination.
- Generated `.syms` files and custom direct `ld-new` invocations let tests model plugin/LTO-like replacement objects and linker-script edge cases that compiler-driver links would obscure.

Risks:
- Test behavior is highly environment-sensitive: GCC-only assumptions, native-linker requirements, assembler feature requirements, availability of static linking, TLS dialect support, and plugin support all affect coverage.
- The `sed`-based command rewriting is fragile; changes in compiler-driver flag formatting could break intended `-B` injection or flag stripping.
- Some tests intentionally depend on failure modes (`*.err` rules) and timing (`sleep 1` in incremental tests), which can be brittle across filesystems or toolchain changes.
- Direct linker invocations sometimes bypass the compiler driver specifically to avoid extra objects or symbol versioning noise; mixing those patterns incorrectly would change semantics.
- This file is a large monolith; adding a new test without matching `MOSTLYCLEANFILES`, dependencies, or gating can leave stale artifacts or create false failures in unsupported configurations.

Study notes:
- Start by scanning the conditional blocks; they define the effective capability matrix.
- The helper variables at the top explain most unusual command shapes used later.
- For linker-feature research, the named test groups are more informative than the individual recipe syntax.
- Pay attention to tests that generate artifacts with `readelf`/`objdump` rather than executing binaries; those usually check ABI/layout properties directly.
