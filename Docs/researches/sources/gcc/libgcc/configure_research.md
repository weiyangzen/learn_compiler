# Research: sources/gcc/libgcc/configure

## Purpose
This file is the generated Autoconf configure script for libgcc. Its job is to probe the build/host/target environment, normalize installation paths and feature toggles, run compile/link capability checks, and emit `Makefile`, `auto-target.h`, and multilib configuration state used to build the GNU C runtime library. Because it is generated output, it captures both the high-level intent from `configure.ac` and the low-level shell/M4sh machinery needed to run portably on many systems.

## Important APIs and Data Structures
The script’s “APIs” are its command-line interface and its generated substitutions. Notable user-facing options include `--enable-shared`, `--enable-version-specific-runtime-libs`, `--disable-gcov`, `--enable-decimal-float`, `--with-target-subdir`, `--with-toolexeclibdir`, `--with-slibdir`, and `--with-aix-soname`. Internally it populates Autoconf variables such as `enable_shared`, `version_specific_libs`, `toolexecdir`, `toolexeclibdir`, `slibdir`, `decimal_float`, `fixed_point`, `target_thread_file`, `tmake_file`, and many cached probe results (`libgcc_cv_*`, `gcc_cv_*`).

Generated shell functions and Autoconf helpers implement the procedural framework: option parsing, shell re-exec for compatibility, cache management, compiler feature tests, and output generation. The key generated outputs visible in this file are `ac_config_headers="... auto-target.h:config.in"` and `ac_config_files="... Makefile"`.

Important probe families include:
- Tool discovery: `AR`, `NM`, `RANLIB`, `STRIP`, `LIPO`, `AWK`, compiler, preprocessor, linker behavior.
- Type and header checks: `sizeof(double)`, `sizeof(long double)`, ANSI/system headers, large-file flags.
- Language/runtime capability checks: decimal float, fixed point, PIE/no-PIE flags, SJLJ exceptions, CET, CFI directives, TLS/emutls, hidden visibility, init priority, strub support.
- Target-specialized checks: Xtensa windowed ABI selection, Solaris unwind-section/linker behavior, PowerPC float128 capabilities, MIPS hard-float, glibc versioning, assembler AVX/LSE/variant PCS support, `__getauxval`.

## Control Flow
Execution begins with M4sh bootstrap logic that establishes a Bourne-compatible shell environment, sanitizes variables such as `BASH_ENV`, sets locale and `IFS`, and may re-exec under a more capable shell if needed. It then parses command-line options into Autoconf variables and canonicalizes build/host/target triplets.

After initialization, the script computes source-top relationships (`libgcc_topdir`) and installation paths (`slibdir`, `toolexecdir`, `toolexeclibdir`) from options like `--with-target-subdir`, `--with-cross-host`, and `--enable-version-specific-runtime-libs`. It discovers required tools and aborts early if essentials like `awk` are missing.

The middle of the script is a long sequence of feature probes. Most are implemented as compile/link tests that create `conftest` files, invoke `${CC-cc}` with specialized flags, and cache the result. Results then mutate make/config variables. Examples visible in this generated file include:
- Decimal float and fixed-point support checks assigning `decimal_float` and `fixed_point`.
- An Xtensa-specific compile test that appends `xtensa/t-windowed` to `tmake_file` when `__XTENSA_CALL0_ABI__` is not defined, thereby selecting custom windowed unwind support.
- Visibility and `.cfi_sections .debug_frame` checks that define `vis_hide` and `HAVE_AS_CFI_SECTIONS`.
- TLS and emutls checks that choose runtime TLS implementation details.

The closing phase records config substitutions, emits `Makefile` and `auto-target.h`, and then sources `${libgcc_topdir}/config-ml.in` to drive multilib recursion. Because this is generated Autoconf output, a large amount of shell code exists purely to support robust probing and portable diagnostics rather than libgcc-specific policy.

## Dependencies
The script depends on a POSIX-like shell, Autoconf-generated helper logic, the C compiler named by `CC`, the assembler/linker behind that compiler, standard Unix utilities (`sed`, `grep`, `expr`, `rm`, etc.), and GCC’s top-level support files such as `config-ml.in`, `config.sub`, `config.guess`, and `install-sh`.

It also depends semantically on the target compiler defining preprocessor macros and accepting test snippets for capability detection. The Xtensa branch specifically depends on the compiler either defining or not defining `__XTENSA_CALL0_ABI__`, which the script uses as a proxy for selecting the windowed ABI makefile fragment.

## Integration Points
This script is the build-time integration hub for libgcc. It translates target/host properties into:
- `Makefile` variables that decide what objects and make fragments (`tmake_file`) are built.
- `auto-target.h` preprocessor definitions that target sources consume.
- Multilib recursion through `config-ml.in`.

For the listed subset, the most relevant integration point is the Xtensa unwinder selection path: when the host triplet matches `xtensa*-*` and the compile test indicates the windowed ABI, `tmake_file` gains `xtensa/t-windowed`, which is how the build pulls in the Xtensa custom unwind implementation instead of relying solely on generic libgcc machinery.

The script also integrates with the top-level GCC build through variables like `target_noncanonical`, `with_multisrctop`, and `GCC_TOPLEV_SUBDIRS`, and with packaging/install layout through `toolexeclibdir`, `slibdir`, and version-specific runtime library handling.

## Risks
As generated code, this file is difficult to maintain directly and should not be edited by hand; any behavioral change belongs in `configure.ac` or the imported `.m4` macros. There is therefore a maintenance risk if downstream users patch the script directly and later regenerate it.

Feature probes are only as reliable as their assumptions. Several tests use compile-only heuristics rather than full execution because libgcc is often built in cross environments or before the final runtime exists. The Xtensa windowed-ABI test is a good example: it relies on a preprocessor macro rather than end-to-end validation of unwind behavior. If the compiler macro contract changes, configure can silently select the wrong make fragment.

The script also has the usual Autoconf portability risks: shell quirks, toolchain wrappers that alter diagnostics, and cached probe results that may go stale when the environment changes.

## Test and Build Signals
The primary build signals are successful completion of `./configure`, generation of `Makefile` and `auto-target.h`, and sensible values in `config.log` for the feature probes relevant to the chosen target. For Xtensa, a specific signal is whether the generated `tmake_file` contains `xtensa/t-windowed`.

Other useful signals include:
- `checking whether decimal floating point is supported` and `checking whether fixed-point is supported` results.
- `checking whether the assembler supports CFI directives` and `.cfi_sections .debug_frame` results, which affect unwind metadata generation.
- Tool-discovery results for `AR`, `NM`, `RANLIB`, and `STRIP`, because libgcc cannot build without a coherent binutils toolchain.

There are no unit tests inside the script; validation is through probe outcomes, generated files, and whether subsequent libgcc compilation selects the expected target fragments and succeeds.
