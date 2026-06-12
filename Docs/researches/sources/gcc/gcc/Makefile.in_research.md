# Research: sources/gcc/gcc/Makefile.in

## Purpose
This is GCC's main compiler-directory build script template. It wires configure substitutions, generated-source rules, compiler/link steps, installation flows, and testsuite entry points for the gcc sub-build.

## Important APIs/Data Structures
- Key build variables include `LANGUAGES`, `SUBDIRS`, `TARGET_SYSTEM_ROOT`, `DRIVER_DEFINES`, `GTFILES`, and the many `*_WARN`/`CFLAGS-*` knobs that parameterize host, target, and stage-specific compilation.
- Important build artifacts and rules include `libbackend.a`, `libcommon.a`, `libcommon-target.a`, `xgcc$(exeext)`, `cpp$(exeext)`, generated headers like `options.h`, `bversion.h`, `tree-check.h`, `target-hooks-def.h`, and machine-description outputs such as `insn-*.h`, `insn-*.cc`, `gimple-match-*.cc`, and `gtype.state`.
- Major operational targets include `all`, `selftest`, `install`, `install-plugin`, `install-mkheaders`, `install-gcc-ar`, `check`, and `check-subtargets`.

## Control Flow
- Execution starts from configure substitution: `Makefile.in` is turned into `Makefile`, then the default `all: @ALL@` target dispatches either native or cross build flows selected by configure.
- A large middle section uses stamp-file control flow (`s-options`, `s-mddeps`, `s-gtype`, `s-gimple-match`, etc.) to generate derived sources only when inputs materially change, usually by running generator binaries and then `move-if-change` to avoid needless rebuild churn.
- Later sections orchestrate packaging and validation: install rules populate compiler binaries, plugin headers, `include-fixed`, and fixincludes support files, while `site.exp`, `selftest`, and `check` prepare and launch test execution.

## Dependencies
- Autoconf substitutions such as `@ALL@`, `@srcdir@`, `@CFLAGS@`, `@TARGET_SYSTEM_ROOT_DEFINE@`, and language-selection variables.
- Generator programs built in the same tree, including `genmddeps`, `genemit`, `genrecog`, `genpreds`, `genhooks`, `genmatch`, and `gengtype`.
- Awk scripts and source manifests like `opt-gather.awk`, `opt-read.awk`, `optc-gen.awk`, `passes.def`, `target.def`, machine description files, and documentation templates.

## Integration Points
- It is the integration hub for the `gcc/` subdirectory: language fragments, target description data, generated headers, host tools, documentation, plugin development assets, and the testsuite all plug into this file.
- Its `install-mkheaders` and `include-fixed` handling are the main connection point back to GCC's header-repair pipeline, so `fixincludes` behavior is not isolated from the rest of the compiler build.
- Downstream packagers and bootstrap workflows depend on target names, install names, symlink creation, and `site.exp` contents staying consistent with the larger top-level GCC build.

## Risks
- The file is dense with configure substitutions, shell fragments, and stamp-file conventions; small ordering mistakes can create silent incremental-build skew that only appears in bootstrap or release packaging.
- Many rules embed host- and target-specific behavior, so portability regressions can surface only on niche hosts, non-native builds, or when optional components like plugins and libgdiagnostics are enabled.
- Generated-file pipelines are heavily coupled: an incorrect dependency, stale stamp, or changed generator output can invalidate wide parts of the compiler without an obvious local failure.

## Test/Build Signals
- Top-level build entry points are visible directly in the file: `all: @ALL@`, archive/link rules for `libbackend.a` and `xgcc$(exeext)`, install targets such as `install`, `install-plugin`, and `install-mkheaders`, plus testsuite entry points `selftest`, `check`, and `site.exp`.
- Generated-file rules consistently use stamp targets like `s-options`, `s-mddeps`, `s-gtype`, and `s-gimple-match`, which is a strong signal that incremental rebuild correctness matters as much as raw compilation.
- The file also exposes explicit `fixincludes` installation support through `install-mkheaders`, `s-fixinc_list`, and `include-fixed` handling, tying GCC build output back to the header-fix pipeline.
