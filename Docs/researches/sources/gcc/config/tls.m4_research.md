# Research: sources/gcc/config/tls.m4

## Purpose
This file defines three Autoconf macros that detect thread-local storage support at configure time. `GCC_CHECK_TLS` checks end-to-end TLS viability, including linker and libc behavior. `GCC_CHECK_CC_TLS` narrows the check to compiler and assembler acceptance of `__thread`. `GCC_CHECK_EMUTLS` distinguishes native TLS code generation from emulated TLS support.

## Important APIs/Data Structures
`AC_DEFUN` exports `GCC_CHECK_TLS`, `GCC_CHECK_CC_TLS`, and `GCC_CHECK_EMUTLS` for use in `configure.ac`.
`GCC_ENABLE(tls, yes, [], [Use thread-local storage])` adds the `--enable-tls` configure switch and populates `enable_tls`.
Cache variables `gcc_cv_have_tls`, `gcc_cv_have_cc_tls`, and `gcc_cv_use_emutls` retain probe results across configure reruns.
The macros define preprocessor symbols `HAVE_TLS`, `HAVE_CC_TLS`, and `USE_EMUTLS` when probes succeed.
Transient build state is carried in shell variables such as `CFLAGS`, `LDFLAGS`, `thread_CFLAGS`, and host/target tuples.

## Control Flow
`GCC_CHECK_TLS` first canonicalizes the host, enables the TLS option, and runs a cached probe around a trivial `__thread` program. On native builds it executes the binary, then retries under `-static` when possible to catch static-link failures. If that succeeds, it performs a second-stage libc validation by finding thread flags that allow `pthread_create`, then comparing the address of the same `__thread` object across threads.
In cross builds, runtime execution is unavailable, so the macro falls back to link-time evidence. It verifies plain TLS compilation first, then, on Linux-like hosts, retries in shared-library mode with `-shared`, `-Wl,--no-undefined`, and `-fPIC` to catch targets where TLS works in executables but not DSOs.
`GCC_CHECK_CC_TLS` is simpler: it compiles a `__thread` program and defines `HAVE_CC_TLS` when that succeeds and TLS is enabled.
`GCC_CHECK_EMUTLS` writes a temporary source file, compiles to assembly with `-Werror -S`, scans for `__emutls_get_address`, and marks the target as emulated TLS if that symbol appears.

## Dependencies
The file depends heavily on core Autoconf primitives: `AC_REQUIRE`, `AC_CACHE_CHECK`, `AC_RUN_IFELSE`, `AC_LINK_IFELSE`, `AC_COMPILE_IFELSE`, `AC_LANG_SOURCE`, and `AC_DEFINE`.
`GCC_CHECK_TLS` also depends on `AC_CANONICAL_HOST` and on GCC’s local `GCC_ENABLE` helper.
The libc validation path depends on `<pthread.h>` and a link environment where `pthread_create` can be resolved via bare flags, `-pthread`, or `-lpthread`.
`GCC_CHECK_EMUTLS` depends on shell tools and compiler behavior outside pure Autoconf: it invokes `${CC-cc}` directly and uses `grep` against generated assembly.

## Integration Points
These macros feed configure-time feature selection for GCC runtime and front-end code that needs TLS conditionals in generated headers or `config.h`.
`HAVE_TLS` is the strongest signal because it attempts to validate compiler, linker, and libc together. `HAVE_CC_TLS` is weaker and can still be useful where compilation support exists but full runtime guarantees do not.
`USE_EMUTLS` lets downstream GCC components distinguish ABI or performance differences between native TLS and the emulation helper path.
The `--enable-tls` option gives integrators a manual override layer on top of auto-detection.

## Risks
The probes mix compile, link, and runtime execution, so results can vary with configure host conditions rather than only the target ABI. Native execution tests are stronger but unavailable when cross-compiling.
The libc validation relies on successfully discovering a pthread link mode by trying only three flag patterns. Nonstandard thread link requirements could produce false negatives.
The shared-library retry is explicitly specialized for GNU/Linux-like hosts, so unsupported hosts may escape a DSO-specific TLS failure mode.
`GCC_CHECK_EMUTLS` infers implementation strategy by grepping assembly text for one helper symbol, which is pragmatic but compiler-backend specific.

## Test/Build Signals
Positive signals are cached `yes` values in `gcc_cv_have_tls`, `gcc_cv_have_cc_tls`, and `gcc_cv_use_emutls`, plus emitted `AC_DEFINE` results in generated configuration headers.
Failure signals include inability to compile `__thread`, runtime failures of the TLS address-isolation test, inability to link pthread probes, or assembly output lacking the expected emutls helper call.
Build-system users can also infer outcomes from whether `--enable-tls` combines with successful probes to produce `HAVE_TLS` or `HAVE_CC_TLS`.
