# Research: sources/gcc/libgcc/configure.ac

## Purpose
This file is the authoritative Autoconf source for libgcc configuration. It defines the build policy that later becomes the generated `configure` script: which options libgcc accepts, which environment and toolchain features it probes, which target-specific make fragments it selects, and which substitutions or config headers it emits for downstream compilation.

## Important APIs and Data Structures
The file is built around Autoconf/M4 macros rather than C APIs. The most important entry-point declarations are `AC_INIT([GNU C Runtime Library], 1.0,,[libgcc])`, `AC_CONFIG_SRCDIR([static-object.mk])`, `AC_CONFIG_AUX_DIR($libgcc_topdir)`, and `AC_CONFIG_HEADER(auto-target.h:config.in)`.

Key option and substitution definitions include:
- `AC_ARG_ENABLE(shared)`, `AC_ARG_ENABLE(vtable-verify)`, `AC_ARG_ENABLE(version-specific-runtime-libs)`, `AC_ARG_ENABLE(gcov)`, `AC_ARG_ENABLE(explicit-exception-frame-registration)`, `AC_ARG_ENABLE(tm-clone-registry)`, and `AC_ARG_ENABLE(werror)`.
- `AC_ARG_WITH(target-subdir)`, `AC_ARG_WITH(cross-host)`, `AC_ARG_WITH(ld)`, `AC_ARG_WITH(aix-soname)`, and `AC_ARG_WITH(slibdir)`.
- `AC_SUBST(...)` outputs such as `enable_shared`, `PICFLAG`, `slibdir`, `toolexecdir`, `toolexeclibdir`, `decimal_float`, and `fixed_point`.

The imported GCC-specific macros are also central data/control interfaces: `GCC_PICFLAG`, `GCC_WITH_TOOLEXECLIBDIR`, `GCC_NO_EXECUTABLES`, `GCC_AC_ENABLE_DECIMAL_FLOAT`, `GCC_CHECK_UNWIND_GETIPINFO`, `GCC_CHECK_SJLJ_EXCEPTIONS`, `GCC_CET_FLAGS`, `GCC_AC_THREAD_MODEL`, `GCC_CHECK_CC_TLS`, `GCC_CHECK_EMUTLS`, `GCC_AC_THREAD_HEADER`, and `GCC_BASE_VER`.

## Control Flow
The file starts by including shared GCC `.m4` macro libraries such as `enable.m4`, `tls.m4`, `toolexeclibdir.m4`, `picflag.m4`, `dfp.m4`, `unwind_ipinfo.m4`, `gthr.m4`, `sjlj.m4`, and `cet.m4`. That establishes the macro vocabulary used throughout the rest of configuration.

Early logic computes `libgcc_topdir` from `srcdir`, `with_build_subdir`, and `with_target_subdir`, then sets up auxiliary/config-header generation. It next processes user options that affect installation shape and high-level feature enablement, including shared-library support, vtable verification, AIX soname policy, and version-specific runtime library installation.

The middle of the file performs generic toolchain and language capability checks: tool discovery, compiler/preprocessor setup, large-file support, type sizes, header existence, decimal-float support, fixed-point support, exception model support, CET, thread model, TLS, assembler CFI directives, and several target-architecture capability tests.

Target-specialized control flow is expressed with `case` statements. For this subset, the most relevant branch is the Xtensa one near the later configuration stages:
- For `xtensa*-*` hosts, `AC_COMPILE_IFELSE` compiles a small preprocessor test that deliberately fails when `__XTENSA_CALL0_ABI__` is defined.
- If the compile succeeds, configure appends `xtensa/t-windowed` to `tmake_file`.
- That branch is explicitly documented as selecting custom unwind code for Xtensa windowed ABI.

The file ends by conditionalizing target-specific headers/makefiles, selecting the thread header, computing GCC base version data, honoring `--enable-werror`, and declaring `AC_CONFIG_FILES([Makefile])` plus `AC_CONFIG_COMMANDS([default], ...)` to emit final configuration outputs.

## Dependencies
`configure.ac` depends on the GCC build system’s library of `.m4` includes under `../config/`, plus Autoconf itself to transform this source into `configure`. It also assumes the surrounding libgcc source tree layout, including `static-object.mk`, `config.in`, and the top-level config support directory derived from `libgcc_topdir`.

Its probes depend on a working compiler and binutils suite, but in source form those dependencies are expressed abstractly through Autoconf macros. The Xtensa-specific windowed-ABI check depends on the compiler’s predefined `__XTENSA_CALL0_ABI__` macro contract.

## Integration Points
This file is the policy bridge between GCC’s shared configuration framework and libgcc’s target-specific build rules. It integrates:
- Shared GCC `.m4` infrastructure for features like TLS, decimal float, exception models, and CET.
- Target-specific makefile fragments through `tmake_file`.
- Generated configuration headers through `auto-target.h`.
- Multilib and install-path policy through substituted variables consumed by `Makefile.in`.

For the Xtensa subset, the critical integration point is that `xtensa/t-windowed` selection determines whether the Xtensa custom unwinder and related windowed-ABI support are compiled into libgcc. That makes `configure.ac` the source-of-truth for how the build switches from generic unwind support to the Xtensa-specific path.

## Risks
The primary risk is divergence between intended policy here and the generated `configure` script checked into the tree. Any source edit requires regeneration with the correct Autoconf version; otherwise the checked-in generated script can lag behind the authoritative M4 logic.

Another risk is the density of target-conditional logic. Because many GCC helper macros expand into nontrivial shell probes, small changes can have broad effects that are hard to reason about locally. The Xtensa ABI detection branch is concise, but it assumes that `__XTENSA_CALL0_ABI__` fully distinguishes the need for custom unwind code; if future Xtensa variants complicate that mapping, this single compile test may become insufficient.

There is also a readability risk inherent to Autoconf: much of the real runtime behavior is hidden behind imported macros, so reviewers must often inspect both this file and the generated `configure` output to understand the actual shell logic.

## Test and Build Signals
The main build signal is successful regeneration of `configure` and successful execution of the resulting script. Consistency between the relevant `configure.ac` branches and the generated shell code in `configure` is itself an important verification point.

For this subset, useful signals include:
- The Xtensa compile test resulting in `tmake_file="${tmake_file} xtensa/t-windowed"` when building for windowed-ABI Xtensa.
- Successful generation of `auto-target.h` and `Makefile`.
- Expected probe results for decimal float, fixed point, TLS, exception model, and assembler CFI support, since those values influence what libgcc sources and options are compiled.

There are no embedded tests in `configure.ac`; validation comes from regenerating `configure`, inspecting the emitted shell logic, and observing that the subsequent libgcc build picks the expected target fragments and succeeds.
