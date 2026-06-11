## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/if.c`
Purpose: regression test for `-gkey-instructions` on `if` lowering in both C and C++ modes. Key checks tie `icmp`/`br`, assignment-in-condition stores, C++17 init-statement locals, and `ret` to specific `atomGroup`/`atomRank` values via `!DILocation`; integration is `clang_cc1 -> LLVM IR -> FileCheck`. Risk/study: numbering differs between C and C++ because the C++ init-statement adds extra atoms, so this test is intentionally brittle against debug-info scheduling changes.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-agg.c`
Purpose: verifies aggregate initialization gets key-instruction metadata on semantic stores/copies, not on incidental address-computing GEPs. Important pieces are `llvm.memcpy`, `llvm.memset`, element stores, `-ftrivial-auto-var-init=pattern`, and `implicit-check-not atomGroup/atomRank`; integration covers C and C++ frontends. Risk/study: this is sensitive to IR shape for large/constant aggregates and to whether trivial auto-init stores accidentally become key instructions.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member-memcopyable-2.cpp`
Purpose: checks synthesized copy ctor/assignment for `g` attach key-instruction metadata to a memcpy of adjacent trivial members `h` and `i` after non-trivial member `e f` is handled normally. Symbols: `_ZN1gaSERKS_`, `_ZN1gC2ERS_`, `llvm.memcpy`, `[[gnu::nodebug]]` helper. Risk/study: depends on Clang deciding the tail subobject is memcpy-able and on line 11 remaining the source anchor.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member-memcopyable.cpp`
Purpose: similar to the previous file, but for a single trivial member `h` copied as load/store rather than `memcpy`. Important checks assert the load is rank 2 and the store rank 1 within one atom group for both synthesized copy assignment and copy ctor. Risk/study: fragile against optimization or codegen changes that fold the copy or change the chosen copy primitive.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member.cpp`
Purpose: validates default member initializers in a class produce separate key-instruction atoms for member stores. Symbols are class `Cls`, struct `B`, and the checked `store i32 1` / `store float 5.0`; integration is simple object construction in `fun()`. Risk/study: a compact smoke test for constructor-emitted member init sequencing.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-scalar.c`
Purpose: checks scalar initialization maps constants and computed expressions to key-instruction metadata in C and C++. Important symbols are local `A`, computed `add`, final store to `B`, and return atom. Risk/study: ensures expression computation and destination store share a source atom with rank ordering rather than becoming unrelated debug steps.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-static.cpp`
Purpose: verifies static reference initialization (`static int &b = *a`) groups the load of `a` and store to the backing global into one source atom. Dependencies are C++ static local lowering and LLVM debug metadata on the synthetic global `[[b_addr]]`. Risk/study: useful for studying how static local initialization statements are represented when no user-visible variable store exists on the stack.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/multi-func.c`
Purpose: asserts `atomGroup` numbering resets per function, not globally across a translation unit. Important symbols are `a`, `b`, and their distinct `!DISubprogram` scopes with both starting at atom group 1. Risk/study: catches state leakage in debug-info generation across function boundaries.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/new.cpp`
Purpose: tests C++ `new` expressions where allocation, value initialization, and variable assignment should be grouped as one source atom. Checks cover `_Znwm` call, load of `x`, store into allocated memory, store of pointer into `n`, then a later `*n = x` atom. Risk/study: column-sensitive suffix names (`C12`, `C20`, etc.) show this case also cares about same-line multiple operations.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/return-va-arg.c`
Purpose: verifies returning a struct fetched via `__builtin_va_arg` emits coherent key-instruction metadata for the memcpy into the return slot and the extracted scalar load used by `ret`. Dependencies are varargs lowering, ABI-specific struct return handling, and FileCheck on the `vaarg.end` block. Risk/study: especially relevant for debug stepping around ABI-expanded returns.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/return.c`
Purpose: comprehensive return-statement test covering conditional returns, folded single-return functions, assignment-in-return, implicit `void` return, and C++ reference return. Important configuration: C/C++ split, `gno-column-info`, and explicit discussion that store-to-`retval` and branch share rank 1. Risk/study: this file documents intended stepping tradeoffs and is a key reference for return-path atom semantics.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/switch.c`
Purpose: checks `switch` lowering with assignment conditions, nested switches, and a C++ constant-folded init-statement switch still preserve key-instruction groups. Important symbols are the store to global `g`, switch dispatch branches, nested `B`, and C++ `const int C = 1`. Risk/study: comments note an unresolved design choice about whether the load should belong to the store or the switch branch.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/try-catch.cpp`
Purpose: validates catch-variable materialization gets key-instruction metadata on the load from exception storage and store into local `e`. Dependencies are exception support flags `-fexceptions -fcxx-exceptions` and Itanium EH runtime calls like `__cxa_begin_catch`. Risk/study: throw path is intentionally not fully asserted, so this mainly guards catch binding behavior.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/while.c`
Purpose: tests `while (--A)` atomization, currently splitting decrement/store, compare, and branch into separate atoms. Important checks are `%dec`, the store back to `A.addr`, `icmp`, and `br`; comments explain the stepping tradeoff versus alternative grouping. Risk/study: this is effectively design documentation for current loop-condition stepping behavior.

## `sources/llvm-project/clang/test/DebugInfo/ObjC/lit.local.cfg`
Purpose: local lit config marking Objective-C debug-info tests unsupported on AIX and z/OS. Important config is `unsupported_platforms` plus a feature check against `config.available_features`. Integration role: test-suite gating only. Risk/study: minimal but platform feature names must stay in sync with lit feature registration.

## `sources/llvm-project/clang/test/DebugInfo/ObjCXX/lit.local.cfg`
Purpose: same gating logic as the ObjC variant, but for Objective-C++ tests. Dependencies are lit’s `config.available_features` and `config.unsupported`. Risk/study: duplicated policy means platform support changes require touching both files.

## `sources/llvm-project/clang/test/DebugInfo/RISCV/riscv-v-debuginfo.c`
Purpose: checks DWARF type metadata for RISC-V vector types computes subrange upper bounds from `VLENB` register expression correctly across LMUL and tuple variations. Important symbols are RVV typedefs like `__rvv_int16m2_t`, tuple forms `x2/x4/x8`, and FileCheck fragments over `DIExpression` math. Risk/study: highly ABI/debug-format specific; small backend changes in RVV debug typing can invalidate many formulas.

## `sources/llvm-project/clang/test/DebugInfo/X86/i128-debuginfo.c`
Purpose: regression test that optimized IR still carries a `dbg_value` for `__int128_t` arguments. Important pieces are `-O1`, limited debug info, and `CHECK-LABEL` on `add(i128 %a)`. Risk/study: narrow but useful for large-integer variable location tracking on x86_64.

## `sources/llvm-project/clang/test/Driver/AS_SECURE_LOG_FILE.s`
Purpose: driver test ensuring environment variable `AS_SECURE_LOG_FILE` is forwarded to `cc1as` as `-as-secure-log-file`. Dependencies are the Darwin target and `-###` driver printing. Risk/study: pure option-plumbing check; breaks if assembler option spelling changes.

## `sources/llvm-project/clang/test/Driver/B-opt.c`
Purpose: validates `-B` search-path semantics for locating tools, distinguishing directory prefixes from target-triple-prefixed executables. Important cases cover direct `ld`, prefixed `prefix-ld`, multiple `-B` ordering, and `-print-search-dirs` sanitation for invalid paths. Risk/study: important for toolchain discovery behavior and easy to regress in driver path logic.

## `sources/llvm-project/clang/test/Driver/DTLTO/Inputs/dtlto-helper.py`
Purpose: helper script used by DTLTO tests to derive the resolved clang executable name and whether llvm-driver mode should emit a prepend-arg. Important symbols are `Path.resolve().name`, `sys.argv[2]`, and the printed `prepend-arg:` line. Integration role: generates expected substrings consumed by FileCheck in surrounding tests. Risk/study: output format is part of the test contract.

## `sources/llvm-project/clang/test/Driver/DTLTO/dtlto.c`
Purpose: driver regression suite for ThinLTO distributor option forwarding on generic Linux with `lld`. Important options are `-flto=thin`, `-fthinlto-distributor=`, `-Xthinlto-distributor=`, auto-added `--thinlto-remote-compiler`, and unused-argument diagnostics when distributor mode is absent or non-LTO. Risk/study: captures subtle option-conditional forwarding rules, including comma-splitting of distributor args.

## `sources/llvm-project/clang/test/Driver/DTLTO/lit.local.cfg`
Purpose: injects `%llvm-driver` substitution for tests to know whether the current build uses the llvm driver. Important config is a single substitution keyed off the `llvm-driver` available feature. Integration role: parameterizes helper output and expected forwarded args. Risk/study: tiny but central to making the DTLTO tests portable across driver modes.

## `sources/llvm-project/clang/test/Driver/DTLTO/ps5-dtlto.c`
Purpose: PS5-specific DTLTO forwarding test, same feature area as `dtlto.c` but expecting `prospero-lld` and different non-LTO behavior. Important difference: on PS5, distributor arguments are forwarded even without `-flto=thin`. Risk/study: documents target-specific divergence in driver behavior that could be easy to erase accidentally during refactors.

## `sources/llvm-project/clang/test/Driver/Inputs/CUDA-new/usr/local/cuda/include/cuda.h`
Purpose: placeholder header for CUDA toolkit version detection tests. Important symbol is `#define CUDA_VERSION 99010`; integration is entirely via driver-side filesystem probing. Risk/study: the exact number encodes a synthetic “new” toolkit and is not meant as a real API surface.

## `sources/llvm-project/clang/test/Driver/Inputs/CUDA_111/usr/local/cuda/include/cuda.h`
Purpose: version-detection fixture for CUDA 11.1. Only meaningful symbol is `CUDA_VERSION 11010`; dependencies are driver tests that scan fake CUDA installations. Risk/study: keep numeric encoding aligned with NVIDIA’s version macro scheme.

## `sources/llvm-project/clang/test/Driver/Inputs/CUDA_80/usr/local/cuda/include/cuda.h`
Purpose: fake CUDA 8.0 header used solely for toolkit version probing. Important symbol is `CUDA_VERSION 8000`. Risk/study: no API content, just environment detection data.

## `sources/llvm-project/clang/test/Driver/Inputs/CUDA_90/usr/local/cuda/include/cuda.h`
Purpose: fake CUDA 9.0 header for driver tests. Important symbol is `CUDA_VERSION 9000`. Risk/study: same as the other CUDA fixtures.

## `sources/llvm-project/clang/test/Driver/Inputs/DriverKit21.0.1.sdk/SDKSettings.json`
Purpose: fake Apple SDK metadata modeling DriverKit 21.0.1, including deployment range and search paths. Important configuration includes `SupportedTargets.driverkit`, triple components, `BuildVersionPlatformID`, and comments noting this is the first separate DriverKit platform. Risk/study: driver tests depend on this schema and on the historically unusual 21.0.1 version mapping.

## `sources/llvm-project/clang/test/Driver/Inputs/DriverKit23.0.sdk/SDKSettings.json`
Purpose: newer DriverKit SDK fixture with richer metadata like `PlatformFamilyDisplayName`, `SystemPrefix`, and `RecommendedDeploymentTarget`. Integration role: exercises Clang’s SDKSettings parser for modern DriverKit. Risk/study: valid deployment list is curated test data and can go stale if parser expectations evolve.

## `sources/llvm-project/clang/test/Driver/Inputs/FakeOS1.0.sdk/SDKSettings.json`
Purpose: synthetic SDK used to test custom platform/version-map handling. Important fields are `SupportedTargets.fakeos`, `ClangRuntimeLibraryPlatformName`, and `VersionMap` translating `fakeOS` to iOS versions. Risk/study: not a real platform, so parser behavior rather than platform semantics is the point.

## `sources/llvm-project/clang/test/Driver/Inputs/MacOSX10.15.sdk/SDKSettings.json`
Purpose: legacy macOS SDK fixture with both `macosx` and `iosmac` targets plus version mapping between macOS and Mac Catalyst. Important config includes older triples (`macosx`, `ios`+`macabi`) and historical comments about the 10.15.1 SDK being labeled 10.15. Risk/study: useful for studying backward-compatibility logic around Apple SDK metadata irregularities.

## `sources/llvm-project/clang/test/Driver/Inputs/MacOSX15.0.sdk/SDKSettings.json`
Purpose: modern macOS 15.0 SDK fixture with `macosx` and `iosmac` targets and extensive version maps. Important fields include `ClangRuntimeLibraryPlatformName`, `SystemPrefix` for macabi, recommended deployment targets, and long `ValidDeploymentTargets` arrays. Risk/study: broad coverage fixture for Apple driver version inference and deployment validation.

## `sources/llvm-project/clang/test/Driver/Inputs/MacOSX15.1.sdk/SDKSettings.json`
Purpose: same role as the 15.0 fixture but updated for macOS/iOSMac 15.1/18.1. Important difference is the extended `VersionMap` entries for `15.1 <-> 18.1`. Risk/study: paired fixtures let tests verify minor-version-sensitive behavior.

## `sources/llvm-project/clang/test/Driver/Inputs/WatchOS6.0.sdk/SDKSettings.json`
Purpose: watchOS SDK metadata fixture for deployment target validation. Important fields are `SupportedTargets.watchos`, 32-bit/64_32 architectures, and the bounded valid target list up to 6.0. Risk/study: compact but useful for Apple platform defaulting tests.

## `sources/llvm-project/clang/test/Driver/Inputs/XROS1.0.sdk/SDKSettings.json`
Purpose: visionOS/xrOS SDK fixture for device targets. Important config includes `PlatformFamilyName: xrOS`, `DisplayName: visionOS`, runtime platform name `xros`, and version maps to iOS 17.1. Risk/study: tests naming/alias handling between `xros`, `visionOS`, and iOS compatibility metadata.

## `sources/llvm-project/clang/test/Driver/Inputs/XRSimulator1.0.sdk/SDKSettings.json`
Purpose: simulator counterpart to the XROS device SDK. Important differences are `LLVMTargetTripleEnvironment: simulator`, `ClangRuntimeLibraryPlatformName: xrossim`, x86_64 support, and `BuildVersionPlatformID: 12`. Risk/study: useful for verifying simulator/device split in platform resolution.

## `sources/llvm-project/clang/test/Driver/Inputs/aix_ppc_tree/dummy0.s`
Purpose: empty placeholder assembly file used to build fake AIX GCC/driver trees. No symbols or logic; integration role is filesystem presence only. Risk/study: if a test unexpectedly requires assemblable content, this file will not provide it.

## `sources/llvm-project/clang/test/Driver/Inputs/aix_ppc_tree/dummy1.s`
Purpose: second empty placeholder in the fake AIX tree. It exists to satisfy path/discovery patterns rather than compilation semantics. Risk/study: none beyond its role as a sentinel file.

## `sources/llvm-project/clang/test/Driver/Inputs/aix_ppc_tree/dummy2.s`
Purpose: third empty AIX placeholder assembly source for driver-tree tests. Integration is purely structural. Risk/study: same as the other dummy files.

## `sources/llvm-project/clang/test/Driver/Inputs/basic_msp430_tree/msp430-elf/include/stdio.h`
Purpose: empty header used to make a fake MSP430 sysroot/include tree look plausible. No API content; dependency is only driver header-search discovery. Risk/study: tests must not rely on actual declarations from this header.

## `sources/llvm-project/clang/test/Driver/Inputs/config-1.cfg`
Purpose: sample clang config file testing parsing of comments, blank lines, indentation, and multiple arguments. Important options are `-Werror` and `-std=c99`. Risk/study: useful baseline for config-file tokenization behavior.

## `sources/llvm-project/clang/test/Driver/Inputs/config-2.cfg`
Purpose: tests nested config inclusion using `@config-3.cfg`. Integration role is recursive config expansion. Risk/study: relative path resolution is the main behavior under test.

## `sources/llvm-project/clang/test/Driver/Inputs/config-2a.cfg`
Purpose: nested config inclusion variant pointing into a subdirectory: `@config/config-4.cfg`. Risk/study: specifically exercises relative include paths crossing directories.

## `sources/llvm-project/clang/test/Driver/Inputs/config-3.cfg`
Purpose: leaf config file contributing `-Wundefined-func-template`. Integration is via other config fixtures. Risk/study: single-option fixture, useful to isolate inclusion behavior.

## `sources/llvm-project/clang/test/Driver/Inputs/config-4.cfg`
Purpose: multi-argument config fragment for linker/library settings. Important options are `-L/usr/local/lib`, `-lfoo`, and `-stdlib=libc++`. Risk/study: mixes linker-ish and frontend-ish flags, so tests can validate preserved ordering.

## `sources/llvm-project/clang/test/Driver/Inputs/config-5.cfg`
Purpose: malformed/incomplete config fixture ending with bare `-target` after `--serialize-diagnostics diag.ser`. Integration role is error-path testing for missing option arguments. Risk/study: intentional failure fixture.

## `sources/llvm-project/clang/test/Driver/Inputs/config-6.cfg`
Purpose: config file using the explicit `--config=` form to include another config. Integration role: exercises recursive config loading through the long option syntax. Risk/study: verifies the driver treats config inclusion uniformly across spellings.

## `sources/llvm-project/clang/test/Driver/Inputs/config-l.cfg`
Purpose: config fixture for `$`-escaped linker arguments, such as `$-lm` and `$-Wl,-Bstatic`. Important behavior is preserving leading `-` in config parsing. Risk/study: targets a niche but historically fragile config-lexer path.

## `sources/llvm-project/clang/test/Driver/Inputs/config-zos/clang.cfg`
Purpose: z/OS-specific config fixture defining `-DABC=123`. Integration is likely config search and platform-specific fallback naming. Risk/study: minimal leaf used to test config discovery rules, not preprocessing behavior itself.

## `sources/llvm-project/clang/test/Driver/Inputs/config-zos/def.cfg`
Purpose: companion z/OS config leaf defining `-DDEF=456`. Integration role is config search path/resolution. Risk/study: duplicated content with the nested `tst/def.cfg` helps distinguish lookup location.

## `sources/llvm-project/clang/test/Driver/Inputs/config-zos/tst/def.cfg`
Purpose: same macro definition as the sibling file, but in a nested directory to test alternative search roots. Risk/study: content is intentionally identical; only path matters.

## `sources/llvm-project/clang/test/Driver/Inputs/config/config-4.cfg`
Purpose: subdirectory config fixture contributing `-isysroot /opt/data`. Integration role: verifies `@` includes can pull sysroot settings from nested locations. Risk/study: path tokenization with separated argument is the point.

## `sources/llvm-project/clang/test/Driver/Inputs/config/i386-qqq.cfg`
Purpose: target-specific config fixture setting `-target i386`. Used in config auto-selection tests keyed by executable or target name. Risk/study: tiny but part of naming convention coverage.

## `sources/llvm-project/clang/test/Driver/Inputs/config/i386-qqq3.cfg`
Purpose: intentionally odd target config setting `-target i383`, presumably to distinguish which config was selected. Risk/study: helpful when tests need a clearly wrong-but-detectable value.

## `sources/llvm-project/clang/test/Driver/Inputs/config/x86_64-qqq.cfg`
Purpose: target-specific config leaf for `x86_64`. Integration is config auto-selection. Risk/study: paired with near-duplicates to test precedence.

## `sources/llvm-project/clang/test/Driver/Inputs/config/x86_64-qqq2.cfg`
Purpose: second `x86_64` config variant for config name precedence tests. No logic beyond `-target x86_64`. Risk/study: path/name identity, not content, is the interesting dimension.

## `sources/llvm-project/clang/test/Driver/Inputs/config/x86_64.cfg`
Purpose: generic x86_64 target config leaf. Integration role is likely fallback selection when more specific names are absent. Risk/study: another naming-precedence fixture.

## `sources/llvm-project/clang/test/Driver/Inputs/config2/config-4.cfg`
Purpose: alternate directory config fragment containing `-Wall`. Used to distinguish relative include resolution across config roots. Risk/study: simple but useful as a visible marker option.

## `sources/llvm-project/clang/test/Driver/Inputs/config2/i386.cfg`
Purpose: alternate config-root target file setting `-target i386`. Integration is config search path behavior. Risk/study: again, the directory location matters more than content.

## `sources/llvm-project/clang/test/Driver/Inputs/empty-elf-template.yaml`
Purpose: minimal ELF YAML template for object-file fixture generation. Important schema is `!ELF`, `FileHeader`, and placeholders `[[BITS]]` / `[[ENCODING]]`. Integration role: input to yaml2obj-style workflows in tests. Risk/study: intentionally skeletal, so consumers must not expect sections/symbols.

## `sources/llvm-project/clang/test/Driver/Inputs/empty-x86_64-apple-darwin.yaml`
Purpose: minimal Mach-O object fixture captured via `obj2yaml`. Important structure is a 64-bit `LC_SEGMENT_64` and `LC_BUILD_VERSION` load command. Risk/study: useful baseline object for Darwin driver/linker tests; metadata like `minos`/`sdk` is part of the contract.

## `sources/llvm-project/clang/test/Driver/Inputs/empty.cfg`
Purpose: empty config file used to test no-op config handling. No symbols. Risk/study: catches regressions where empty configs spuriously error or inject defaults.

## `sources/llvm-project/clang/test/Driver/Inputs/empty.cpp`
Purpose: empty C++ source placeholder for driver tests requiring a file input. Integration is file existence only. Risk/study: any test expecting actual compilation output must provide flags that tolerate emptiness.

## `sources/llvm-project/clang/test/Driver/Inputs/header-unit-01.hh`
Purpose: empty header-unit placeholder. Integration is likely C++ modules/header-unit driver plumbing rather than parsing content. Risk/study: content-free by design.

## `sources/llvm-project/clang/test/Driver/Inputs/header0.h`
Purpose: trivial header fixture with only a comment. Used when include graph shape matters but declarations do not. Risk/study: safe sentinel.

## `sources/llvm-project/clang/test/Driver/Inputs/header1.h`
Purpose: another trivial header fixture. Integration likely with include-order or dependency-generation tests. Risk/study: none.

## `sources/llvm-project/clang/test/Driver/Inputs/header2.h`
Purpose: include-chain fixture that includes `"header1.h"`. Important dependency is the explicit nested include. Risk/study: used to test transitive header scanning/dependency emission.

## `sources/llvm-project/clang/test/Driver/Inputs/header3.h`
Purpose: trivial standalone header placeholder. Integration is likely file enumeration. Risk/study: none.

## `sources/llvm-project/clang/test/Driver/Inputs/header4.h`
Purpose: another placeholder header for tests that need multiple distinct header names. Risk/study: none.

## `sources/llvm-project/clang/test/Driver/Inputs/hip.h`
Purpose: minimal HIP runtime shim for driver/frontend tests. Important symbols are attribute macros (`__global__`, `__device__`, etc.), `dim3`, `hipStream_t`, `hipConfigureCall`, `__hipPushCallConfiguration`, and `hipLaunchKernel`. Risk/study: intentionally incomplete and only suitable for syntax/driver coverage, not semantic HIP API fidelity.

## `sources/llvm-project/clang/test/Driver/Inputs/hipstdpar/hipstdpar_lib.hpp`
Purpose: empty placeholder library header for HIP stdpar-related driver tests. Integration is path existence only. Risk/study: tests must not assume any API surface here.

## `sources/llvm-project/clang/test/Driver/Inputs/iPhoneOS13.0.sdk/SDKSettings.json`
Purpose: fake iOS 13.0 SDK metadata fixture. Important config is `SupportedTargets.iphoneos`, ARM arch list, and allowed deployment targets from 8.0 to 13.0. Risk/study: simple Apple SDK parser input used for deployment/version logic.

## `sources/llvm-project/clang/test/Driver/Inputs/module/simple.h`
Purpose: tiny module/header fixture exposing `MODULE_MACRO 10`. Integration role: module or header-search tests that need visible preprocessing output. Risk/study: a single macro keeps downstream expectations stable.

## `sources/llvm-project/clang/test/Driver/Inputs/multilib/empty.yaml`
Purpose: minimal multilib config with empty `Variants` and `Mappings`. Integration is multilib parser smoke testing. Risk/study: should parse but select nothing.

## `sources/llvm-project/clang/test/Driver/Inputs/multilib/multilib-custom-flags.yaml`
Purpose: multilib fixture defining a custom flag `flag` with values `foo` and `bar`, defaulting to `foo`. Integration role: exercises flag schema parsing independent of actual mappings. Risk/study: no variants means only config loading, not library resolution, is under test.

## `sources/llvm-project/clang/test/Driver/Inputs/pchfile.cpp`
Purpose: empty source placeholder for PCH-related driver tests. Risk/study: semantics come from flags and companion header, not this file.

## `sources/llvm-project/clang/test/Driver/Inputs/pchfile.h`
Purpose: PCH error-path fixture that emits `#error nope1` when `ERR_HEADER` is defined. Integration role: tests whether precompiled header creation/use propagates macro state correctly. Risk/study: deliberately binary outcome.

## `sources/llvm-project/clang/test/Driver/Inputs/rocm-invalid/include/hip/hip_runtime.h`
Purpose: empty invalid-ROCm header placeholder used to simulate a broken ROCm installation. Integration is driver path detection, not compilation. Risk/study: absence of content is intentional.

## `sources/llvm-project/clang/test/Driver/Inputs/rocm/include/hip/hip_runtime.h`
Purpose: empty valid-ROCm header placeholder for installation detection tests. Distinction from `rocm-invalid` is filesystem location, not contents. Risk/study: same constraint as above.

## `sources/llvm-project/clang/test/Driver/Inputs/solaris_sparc_tree/usr/gcc/4.8/include/c++/4.8.2/sparc-sun-solaris2.11/bits/gthr.h`
Purpose: empty header placed inside a fake Solaris SPARC GCC tree so the driver can detect libstdc++ layout. Integration is path probing only. Risk/study: header name/location matters, content does not.

## `sources/llvm-project/clang/test/Driver/Inputs/solaris_x86_tree/usr/gcc/4.9/include/c++/4.9.4/i386-pc-solaris2.11/bits/gthr.h`
Purpose: x86 Solaris analog of the previous fake GCC-tree header. Integration is driver toolchain discovery. Risk/study: no declarations by design.

## `sources/llvm-project/clang/test/Driver/Inputs/wildcard1.c`
Purpose: empty C source used in driver tests involving file-type discrimination and wildcard/path handling. Risk/study: no code means only driver behavior is visible.

## `sources/llvm-project/clang/test/Driver/Inputs/wildcard2.c`
Purpose: second empty wildcard fixture. Integration role is usually multi-input expansion tests. Risk/study: same as `wildcard1.c`.

## `sources/llvm-project/clang/test/Driver/O.c`
Purpose: minimal driver test that normalizes bare `-O` to `-O1` while preserving explicit `-O0` and `-O1`. Integration is `-###` cc1 argument inspection. Risk/study: tiny but important for command-line compatibility.

## `sources/llvm-project/clang/test/Driver/Ofast.c`
Purpose: extensive driver test for `-Ofast` interactions with fast-math, strict aliasing, vectorization, target defaults, and warning text. Important config is cross-target coverage (Linux GNU and Windows MSVC), rightmost-option precedence, and expectation that `-Ofast` injects `-ffast-math` but not always `-relaxed-aliasing`. Risk/study: central reference for current `-Ofast` semantics.

## `sources/llvm-project/clang/test/Driver/SOURCE_DATE_EPOCH.c`
Purpose: verifies `SOURCE_DATE_EPOCH` environment variable is forwarded as `-source-date-epoch` to cc1. Integration is deterministic-build plumbing only. Risk/study: pure environment-to-driver mapping.

## `sources/llvm-project/clang/test/Driver/Wframe-larger-than.c`
Purpose: checks parsing, enabling/disabling, and diagnostics mapping for `-Wframe-larger-than=` plus pragma debug output. Important symbols are `-fwarn-stack-size`, `#pragma clang diagnostic`, and `#pragma clang __debug diag_mapping`. Risk/study: validates both option argument parsing and diagnostic state transitions.

## `sources/llvm-project/clang/test/Driver/Wp-args.c`
Purpose: tests extraction of preprocessor dependency flags from `-Wp,` syntax and response-file expansion inside `-Wp,@file`. Important cases are `-MD`, `-MMD`, generated dependency file names, and `TEST` macro injection via the response file. Risk/study: important for compatibility with large external build systems.

## `sources/llvm-project/clang/test/Driver/XRay/xray-ignore-loops-flags.cpp`
Purpose: simple driver plumbing check that `-fxray-ignore-loops` reaches `-cc1`. Integration is direct `-###` argument inspection. Risk/study: tiny flag-forwarding regression test.

## `sources/llvm-project/clang/test/Driver/XRay/xray-instrument.c`
Purpose: tests `-fxray-instrument` support matrix across targets and host/device offloading cases. Important configuration includes supported FreeBSD/macOS targets, rejection on Windows and HIP device compilation, and acceptance with `-Xarch_host`. Risk/study: ensures host-only application of XRay flags in offload builds.

## `sources/llvm-project/clang/test/Driver/XRay/xray-instrumentation-bundles-flags.cpp`
Purpose: checks forwarding of `-fxray-instrumentation-bundle=function`. Integration is one-step `-###` inspection. Risk/study: narrow option spelling guard.

## `sources/llvm-project/clang/test/Driver/XRay/xray-mode-flags.cpp`
Purpose: validates XRay runtime mode selection and additive override rules. Important symbols/config are `-fxray-modes=xray-fdr|xray-basic|all|none`, target-dependent defaults, and expected runtime library names. Risk/study: this is the main spec for user-facing XRay mode composition at driver level.

## `sources/llvm-project/clang/test/Driver/XRay/xray-nolinkdeps.cpp`
Purpose: tests whether XRay runtime link dependencies are added by default and suppressed by `-fno-xray-link-deps` or `-shared`. Important check is presence/absence of whole-archive `clang_rt.xray`. Risk/study: link-time behavior only; compile-stage flags may still be enabled.

## `sources/llvm-project/clang/test/Driver/XRay/xray-shared.cpp`
Purpose: validates `-fxray-shared` support only on selected PIC-capable targets. Important cases are target allow/deny list, required `-fPIC`, and Darwin’s implicit PIC on 64-bit. Risk/study: combination-policy test, not runtime functionality.

## `sources/llvm-project/clang/test/Driver/Xarch.c`
Purpose: tests architecture-qualified options via `-Xarch_*`, including matching, unused-argument warnings, invalid protected flags (`-o`, `-S`), linker argument forwarding, and alias `amd64`. Risk/study: important for fat-binary and offload-style argument partitioning.

## `sources/llvm-project/clang/test/Driver/Xclangas.s`
Purpose: verifies `-Xclangas` and `-Xclangas=` are forwarded to `-cc1as`. Important detail is target-feature pair `-target-feature +v5t`; test is XFAIL on AIX. Risk/study: assembler-frontend argument forwarding only.

## `sources/llvm-project/clang/test/Driver/Xlinker-args.c`
Purpose: checks `-Xlinker` and `-Wl,` forwarding quirks across Darwin, MinGW, AIX, and Windows `link.exe`. Important case is Darwin intentionally dropping `--no-demangle` while preserving other arguments. Risk/study: platform-specific linker-driver normalization behavior is the core contract.

## `sources/llvm-project/clang/test/Driver/aarch64-a64fx.c`
Purpose: CPU-name driver test ensuring `-mcpu=a64fx` selects that CPU while `-mtune=a64fx` leaves target CPU `generic`. Integration covers both `aarch64` and `arm64` spellings. Risk/study: representative pattern for many later AArch64 CPU tests.

## `sources/llvm-project/clang/test/Driver/aarch64-bf16.c`
Purpose: checks explicit enabling/disabling of `+bf16` and coexistence with `+sve` on AArch64 architecture strings. Important behavior is feature toggling on Armv8.5-A where BF16 is optional. Risk/study: concise architecture-extension parser test.

## `sources/llvm-project/clang/test/Driver/aarch64-call-saved-x-register.c`
Purpose: validates `-fcall-saved-xN` options map to `+call-saved-xN` target features for allowed registers x8-x15 and x18. Important integration is both individual and combined flag emission. Risk/study: ABI-affecting register reservation behavior at driver level.

## `sources/llvm-project/clang/test/Driver/aarch64-carmel.c`
Purpose: CPU recognition test for NVIDIA Carmel, with `-mcpu` selecting `carmel` and `-mtune` not changing target CPU from `generic`. Covers both `aarch64` and `arm64`. Risk/study: purely driver mapping.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a320.c`
Purpose: tests that `cortex-a320` is rejected for 32-bit Arm but accepted for AArch64. Important checks are the unsupported `-mcpu` diagnostic and successful `-target-cpu cortex-a320` on AArch64. Risk/study: target-family filtering, not feature semantics.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a34.c`
Purpose: CPU/tune and endianness mapping test for `cortex-a34`. Important coverage includes `aarch64`, `arm64`, big-endian triples, and little-endian overrides. Risk/study: validates that endianness affects triple spelling, not CPU recognition.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a35.c`
Purpose: same class of CPU/tune/endian driver test for `cortex-a35`. Important checks include both `aarch64` and `arm64` spellings and BE variants. Risk/study: regression coverage for a common baseline CPU name.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a510.c`
Purpose: verifies `cortex-a510` defaults do not imply crypto subfeatures, while `+crypto` enables `aes`, `sha2`, `sha3`, and `sm4`. Integration is `-mcpu` parsing with extension suffixes. Risk/study: captures nuanced subfeature policy on modern Arm cores.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a53.c`
Purpose: standard CPU/tune test for `cortex-a53`, including BE handling and `arm64` aliases. Risk/study: representative legacy core mapping and one of the most likely names to regress in table refactors.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a55.c`
Purpose: same CPU/tune mapping test for `cortex-a55`. Important detail is maintaining `generic` target CPU under `-mtune`. Risk/study: ordinary table-lookup regression guard.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a57.c`
Purpose: CPU/tune mapping test for `cortex-a57`, including precedence when both `-mcpu` and `-mtune` are present. Important check: `-mcpu` wins regardless of ordering. Risk/study: documents option precedence as well as CPU recognition.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a710.c`
Purpose: modern-core variant of the A510 test, verifying `cortex-a710` does not default crypto features but `+crypto` adds them. Risk/study: useful for subfeature inheritance tables on Armv9-class CPUs.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a72.c`
Purpose: CPU/tune/endian mapping test for `cortex-a72`, plus `-mcpu` vs `-mtune` precedence. Risk/study: another stable CPU-name regression test.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a73.c`
Purpose: CPU/tune mapping and endianness test for `cortex-a73`, with one precedence case showing `-mcpu` wins over `-mtune`. Risk/study: ordinary target-cpu table coverage.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a75.c`
Purpose: CPU/tune mapping test for `cortex-a75` across `aarch64` and `arm64`. Risk/study: simple regression guard for name resolution.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a76.c`
Purpose: CPU/tune mapping test for `cortex-a76`. Integration mirrors other CPU-name tests. Risk/study: useful because later feature-detection tests use A76 as a reference CPU.

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-x2.c`
Purpose: high-end core test ensuring `cortex-x2` defaults do not enable crypto subfeatures but `+crypto` does. Important target features checked are `aes`, `sha2`, `sha3`, `sm4`. Risk/study: same policy space as A510/A710.

## `sources/llvm-project/clang/test/Driver/aarch64-cpu-defaults-appleos26.c`
Purpose: verifies Apple OS version-dependent default CPUs, especially new defaults for iOS/watchOS/tvOS 26. Important mappings: `apple-a12` for iOS 26 arm64, `apple-s6`/`apple-s9` for watchOS 26, and `apple-a7` for tvOS 26 arm64. Risk/study: documents product-policy logic rather than generic Arm architecture rules.

## `sources/llvm-project/clang/test/Driver/aarch64-cssc.c`
Purpose: checks `+cssc` target feature enablement across architecture levels where FEAT_CSSC is optional or implied. Important outputs are LLVM IR `target-features` strings containing `+cssc` or `-cssc`. Risk/study: extension-availability matrix regression test.

## `sources/llvm-project/clang/test/Driver/aarch64-d128.c`
Purpose: verifies optional `+d128` handling on Armv9.4-A and explicit disable via `+nod128`. Integration is simple `-###` feature emission. Risk/study: narrow feature-toggle guard.

## `sources/llvm-project/clang/test/Driver/aarch64-dotprod.c`
Purpose: tests dot-product feature availability: absent by default on older generic arches, enabled explicitly with `+dotprod`, and implied by selected CPUs like A75/A76/A55/R82. Risk/study: covers both architecture-string and CPU-table derivation paths.

## `sources/llvm-project/clang/test/Driver/aarch64-execute-only.c`
Purpose: ensures `-mexecute-only` is accepted by the driver for codegen contexts but ignored with a warning on assembler inputs. Important config includes sysroot/multilib variations and `-fdriver-only`. Risk/study: distinguishes compilation-phase applicability.

## `sources/llvm-project/clang/test/Driver/aarch64-exynox-m3.c`
Purpose: CPU/tune/endian test for Samsung `exynos-m3`. Important behavior is plain CPU selection without extra architecture feature assertions under `-mtune`. Risk/study: spelling regression only.

## `sources/llvm-project/clang/test/Driver/aarch64-exynox-m4.c`
Purpose: CPU mapping test for `exynos-m4`, notable because `-mcpu` should also imply `+v8.2a` while `-mtune` should not. Risk/study: catches accidental leakage of architecture features from tune-only mode.

## `sources/llvm-project/clang/test/Driver/aarch64-exynox-m5.c`
Purpose: same pattern as M4 for `exynos-m5`: `-mcpu` implies `+v8.2a`, `-mtune` stays generic. Risk/study: protects CPU feature table correctness.

## `sources/llvm-project/clang/test/Driver/aarch64-falkor.c`
Purpose: CPU/tune mapping test for Qualcomm Falkor across `aarch64` and `arm64`. Risk/study: basic recognition regression.

## `sources/llvm-project/clang/test/Driver/aarch64-features.c`
Purpose: broad AArch64 driver policy test for defaults like unwind tables, unsigned `char`, FMV enablement, and outline atomics across targets and runtimes. Important variables are target OS, `rtlib`, GCC toolchain version, `-m(no-)fmv`, and `-m(no-)outline-atomics`. Risk/study: one of the densest AArch64 driver behavior specs in this subset.

## `sources/llvm-project/clang/test/Driver/aarch64-fix-cortex-a53-835769.c`
Purpose: tests when the `+fix-cortex-a53-835769` workaround is defaulted, explicitly enabled, or disabled. Important target-dependent defaults include Android/Fuchsia and architecture-level suppression at `armv8.1-a`. Risk/study: platform-policy and CPU/arch interplay.

## `sources/llvm-project/clang/test/Driver/aarch64-fixed-call-saved-x-register.c`
Purpose: validates `-ffixed-x18` and `-fcall-saved-x18` can coexist, emitting both `+reserve-x18` and `+call-saved-x18`. Risk/study: checks feature combination, not exclusivity.

## `sources/llvm-project/clang/test/Driver/aarch64-fixed-x-register.c`
Purpose: exhaustive mapping test for `-ffixed-xN`, including supported registers, rejected registers, and multi-flag composition. Important behavior is conversion to `+reserve-xN` target features and explicit unsupported-option diagnostics. Risk/study: ABI- and register-allocation-relevant driver contract.

## `sources/llvm-project/clang/test/Driver/aarch64-fmv.c`
Purpose: focused FMV policy test showing when AArch64 function multiversioning is enabled or disabled based on target, Android API level, runtime library, and explicit `-mno-fmv`. Risk/study: overlaps `aarch64-features.c` but isolates FMV defaults as a standalone spec.

## `sources/llvm-project/clang/test/Driver/aarch64-fp16.c`
Purpose: extensive matrix for `fullfp16`/`fp16fml` interactions across Armv8.x levels and feature-order combinations. Important checks cover defaults, implied `+fullfp16` when `+fp16fml` is set, negative modifiers, and coexistence with other features like `+profile`. Risk/study: large canonical reference for AArch64 feature implication rules.

## `sources/llvm-project/clang/test/Driver/aarch64-fujitsu-monaka.c`
Purpose: CPU/tune mapping test for `fujitsu-monaka`. Integration matches other CPU-name tests. Risk/study: modern vendor-specific CPU name coverage.

## `sources/llvm-project/clang/test/Driver/aarch64-gnutools.c`
Purpose: ensures a fake GNU toolchain for `aarch64-none-elf` is discovered correctly when using the external assembler. Important behavior is selecting `as` from the provided GCC tree. Risk/study: toolchain path probing only.

## `sources/llvm-project/clang/test/Driver/aarch64-hbc.c`
Purpose: tests `+hbc` target feature enablement where FEAT_HBC is optional or implied by later architecture revisions. Important outputs are IR `target-features` strings. Risk/study: straightforward feature-availability coverage.

## `sources/llvm-project/clang/test/Driver/aarch64-i8mm.c`
Purpose: checks `+i8mm` availability as optional on Armv8.5-A and default/implied on Armv8.6-A. Integration is via emitted LLVM IR `target-features`. Risk/study: architecture-level matrix test.

## `sources/llvm-project/clang/test/Driver/aarch64-implied-sme-features.c`
Purpose: detailed test of SME feature implication, reversion, conflicts with `bf16`, and subfeature behavior (`sme-i16i64`, `sme-f64f64`, `ssve-*`, `sme2`, `sme-tmop`, `sme-mop4`). Risk/study: this is core documentation for Clang’s feature-resolution algorithm when mutually dependent AArch64 extensions are combined.

## `sources/llvm-project/clang/test/Driver/aarch64-implied-sve-features.c`
Purpose: analogous to the SME file, but for SVE/SVE2 and subfeatures such as bitperm, AES, SHA3, and SM4. Important behavior includes implication, negative modifiers, conflict resolution, and overriding CPU-default feature sets. Risk/study: essential reference for extension dependency ordering and conflict handling.

## `sources/llvm-project/clang/test/Driver/aarch64-ite.c`
Purpose: verifies optional `+ite` support on newer AArch64 architectures and rejection on pre-v8 Arm. Important cases are enable, disable, and invalid `armv7-a+ite`. Risk/study: small parser/feature-gating test.

## `sources/llvm-project/clang/test/Driver/aarch64-kryo.c`
Purpose: CPU/tune mapping test for Qualcomm Kryo. Integration is standard `-mcpu`/`-mtune` resolution across `aarch64` and `arm64`. Risk/study: name-table regression guard.

## `sources/llvm-project/clang/test/Driver/aarch64-lrcpc3.c`
Purpose: checks optional `+rcpc3` availability on supported architecture revisions and invalidity before Armv8. Important behavior is explicit `+rcpc3` emission and acceptance on both Armv8.2+/Armv9 lines. Risk/study: parser/feature table coverage.

## `sources/llvm-project/clang/test/Driver/aarch64-ls64.c`
Purpose: tests `+ls64` opt-in and default absence, including `+nols64`. Important note is that the accelerator extension is disabled by default even where architecturally available. Risk/study: guards against accidental default enablement.

## `sources/llvm-project/clang/test/Driver/aarch64-lse128.c`
Purpose: verifies optional `+lse128` toggle handling on Armv9.4-A. Integration is a simple `-###` feature emission check. Risk/study: narrow extension parser test.

## `sources/llvm-project/clang/test/Driver/aarch64-mac-cpus.c`
Purpose: defines default CPU policy for Mac-based arm64/arm64e targets, expecting `apple-m1` plus `+v8.4a`, while validating explicit `-mcpu` mappings and Apple’s `apple-m1 -> apple-a14` normalization. Risk/study: not generic Arm behavior; this encodes Apple platform policy.

## `sources/llvm-project/clang/test/Driver/aarch64-march.c`
Purpose: broad parser test for `-march`, covering default `v8a`, `v8r`, Armv9 implication of `sve`/`sve2`, mixed-case acceptance, and diagnostics that report the first invalid architecture or extension. Risk/study: main regression file for AArch64 architecture-string parsing and validation.

## `sources/llvm-project/clang/test/Driver/aarch64-mcpu-native.c`
Purpose: tests host CPU detection for `-mcpu=native`/`-march=native` using injected `LLVM_CPUINFO` fixtures, plus `--print-enabled-extensions` output formatting. Important symbols are fake host profiles like `neoverse-n1`, `cortex-a57`, `cortex-a72`, and `cortex-a76`. Risk/study: combines host-detection, extension-reporting UX, and driver CPU selection.

## `sources/llvm-project/clang/test/Driver/aarch64-mcpu.c`
Purpose: large CPU-name recognition suite covering generic defaults, Apple target defaults, many modern Arm/Neoverse/vendor cores, case-insensitive parsing, and `-mcpu` precedence over `-mtune`. Risk/study: canonical lookup-table regression test for AArch64 CPU spellings.

## `sources/llvm-project/clang/test/Driver/aarch64-mgeneral_regs_only.c`
Purpose: validates `-mgeneral-regs-only` disables floating-point and NEON via `-fp-armv8` and `-neon` target features. Integration is direct cc1 argument inspection. Risk/study: ABI/codegen policy toggle.

## `sources/llvm-project/clang/test/Driver/aarch64-mlr-for-calls-only.c`
Purpose: checks `-mlr-for-calls-only` maps to `+reserve-lr-for-ra`. Integration is a single-feature driver test. Risk/study: specialized register-allocation policy flag.

## `sources/llvm-project/clang/test/Driver/aarch64-mops.c`
Purpose: tests `+mops` enablement where FEAT_MOPS is optional or implied on later architectures. Important outputs are IR `target-features` with `+mops` or `-mops`. Risk/study: standard extension availability guard.

## `sources/llvm-project/clang/test/Driver/aarch64-mte.c`
Purpose: checks Memory Tagging Extension exposure via `+memtag`, `+mte`-capable CPUs like `cortex-a510`, and explicit `-mte` disabling with `+nomemtag`. Risk/study: distinguishes opt-in/default-absent behavior.

## `sources/llvm-project/clang/test/Driver/aarch64-mtune-apple-macos.c`
Purpose: tests Apple Silicon macOS tuning defaults, where default target CPU is `apple-m1` but default tune CPU is `apple-m5`. Important interactions cover explicit `-mtune`, `-march`, and `-mcpu` with/without tune override. Risk/study: captures Apple-specific policy separate from generic AArch64 tuning.

## `sources/llvm-project/clang/test/Driver/aarch64-mtune.c`
Purpose: generic AArch64 `-mtune` support test, ensuring no default tune CPU, correct tuning names, and interaction with `-march` and `-mcpu`. Risk/study: baseline spec for tune-only behavior.

## `sources/llvm-project/clang/test/Driver/aarch64-multilib-pauthabi.c`
Purpose: regression test that the `pauthtest` ABI selects the correct multilib include directory under a fake sysroot. Important output is `-internal-externc-isystem .../usr/include/aarch64-linux-pauthtest`. Risk/study: ties ABI spelling directly to multilib path resolution.

## `sources/llvm-project/clang/test/Driver/aarch64-multilib-rcpc3.c`
Purpose: ensures multilib flag synthesis from `-march=...+rcpc3` does not produce empty anonymous extensions resulting in `++`. Important check is presence of `+rcpc+rcpc3+` without duplicate plus signs. Risk/study: subtle regression in option-to-multilib-flag canonicalization.

## `sources/llvm-project/clang/test/Driver/aarch64-negative-modifiers-for-default-features.c`
Purpose: checks negative modifiers can disable features that would otherwise be default for Armv8.5-A, specifically `flagm`, `sb`, and `ssbs`. Risk/study: important for ensuring explicit user disable flags override architecture defaults cleanly.

## `sources/llvm-project/clang/test/Driver/aarch64-nvidia-olympus.c`
Purpose: CPU/tune mapping test for NVIDIA `olympus`. Integration is conventional `-mcpu` vs `-mtune` resolution. Risk/study: vendor CPU-name coverage.

## `sources/llvm-project/clang/test/Driver/aarch64-oryon-1.c`
Purpose: CPU/tune test for Qualcomm `oryon-1`, notable because `-mcpu` also implies `+v8.6a` and still obeys `-mcpu` over `-mtune`. Risk/study: combines CPU aliasing with architecture-feature implication.

## `sources/llvm-project/clang/test/Driver/aarch64-outliner.c`
Purpose: verifies `-moutline` and `-mno-outline` translate to the expected LLVM backend flags controlling the machine outliner. Important outputs are `-mllvm -enable-machine-outliner` and `-enable-machine-outliner=never`. Risk/study: backend pass control at driver layer.

## `sources/llvm-project/clang/test/Driver/aarch64-pauth-lr.c`
Purpose: checks `-mbranch-protection=pac-ret+pc...` variants map to return-address signing options plus `-mbranch-protection-pauth-lr`, with optional BTI and B-key selection. Risk/study: security-option lowering test specific to LR-authenticated PAC mode.

## `sources/llvm-project/clang/test/Driver/aarch64-perfmon.c`
Purpose: validates `+pmuv3`/`+perfmon` feature enablement on supported arches and disablement via `nopmuv3`. Risk/study: simple extension toggle, with CPU-derived negative case on `cortex-a520+nopmuv3`.

## `sources/llvm-project/clang/test/Driver/aarch64-predres.c`
Purpose: tests `+predres` availability via explicit `-march` and CPU defaults (`cortex-a520`), plus opt-out with `nopredres`. Risk/study: default-vs-explicit feature handling.

## `sources/llvm-project/clang/test/Driver/aarch64-ptrauth.c`
Purpose: very broad test for pointer-authentication-related driver flags, ABI gating, target support, default enablement under Linux `pauthtest`, Darwin partial support, incompatibilities with branch-protection options, and diagnostics for unsupported combinations. Important flags include the many `-fptrauth-*` switches, `-faarch64-jump-table-hardening`, `-mabi=pauthtest`, and branch-protection/sign-return controls. Risk/study: this is the primary spec file for AArch64 PAuth driver policy.

## `sources/llvm-project/clang/test/Driver/aarch64-rand.c`
Purpose: checks `+rng` maps to `+rand`, is implied by some arches/CPUs, and can be disabled with `norng`. Risk/study: standard extension toggle test.

## `sources/llvm-project/clang/test/Driver/aarch64-ras.c`
Purpose: tests RAS feature defaults and overrides, including explicit enable on v8a, default enable on v8.2a, and disable via `noras`. Risk/study: interesting because comments note some combinations are not architecturally valid but still accepted as driver feature toggles.

## `sources/llvm-project/clang/test/Driver/aarch64-rcpc.s`
Purpose: assembler-input driver test for RCPC feature enablement through `-march` and CPU defaults, plus disable via `norcpc`. Risk/study: verifies feature forwarding works for assembly, not just C/C++ frontends.

## `sources/llvm-project/clang/test/Driver/aarch64-rdm.c`
Purpose: checks `+rdm`/`+rdma` synonyms, CPU defaults, and explicit disabling, including the fact that Armv8.1-A defaults can be negated. Risk/study: good example of alias handling in feature names.

## `sources/llvm-project/clang/test/Driver/aarch64-security-options.c`
Purpose: exercises generic AArch64 return-address signing and branch-protection driver lowering, including `-msign-return-address`, `-mbranch-protection=standard`, conflict precedence, and diagnostics for bad values. Important emitted flags are `-msign-return-address=*`, key selection, `-mbranch-target-enforce`, and `-mguarded-control-stack`. Risk/study: high-signal policy file for non-PAuthABI security options.

## `sources/llvm-project/clang/test/Driver/aarch64-soft-float-abi.c`
Purpose: validates when `-mabi=aapcs-soft` is allowed or rejected on AArch64 depending on whether FP/NEON are available. Important cases contrast `-march=...+nofp` and `-mgeneral-regs-only` against default hard-float setups. Risk/study: ABI-validation rather than target-feature parsing.

## `sources/llvm-project/clang/test/Driver/aarch64-ssbs.c`
Purpose: checks SSBS enablement through explicit `+ssbs`, CPU defaults, and disable with `nossbs`. Risk/study: straightforward feature toggle coverage.

## `sources/llvm-project/clang/test/Driver/aarch64-sve-vector-bits.c`
Purpose: comprehensive driver/front-end test for `-msve-vector-bits` and `-msve-streaming-vector-bits`, mapping user values to `-mvscale-*` cc1 flags and validating attribute usage constraints. Important symbols are `arm_sve_vector_bits(256)` attributes and accepted bit counts `128..2048` or `scalable`. Risk/study: combines codegen configuration with source-level attribute diagnostics.

## `sources/llvm-project/clang/test/Driver/aarch64-sve.c`
Purpose: tests base `+sve` enablement and optional matrix-multiply extensions `f32mm` and `f64mm`. Important behavior is that `f64mm` is never defaulted because it requires wider vectors, while `f32mm` can be requested or implied by architecture level. Risk/study: useful distinction between vector ISA presence and higher-level matrix features.

## `sources/llvm-project/clang/test/Driver/aarch64-sve2.c`
Purpose: confirms Armv9-A defaults to SVE2 but user `+nosve2` cleanly disables only SVE2 while keeping the rest of the v9 feature set. Risk/study: small but important default-negation test.

## `sources/llvm-project/clang/test/Driver/aarch64-target-as-march.s`
Purpose: checks how `-Wa,-march=` and `-Xassembler -march=` apply only to assembler inputs, how multiple values resolve, and how assembler `-march` is kept separate from compiler `-march`. Risk/study: key file for argument routing by input type and last-one-wins semantics.

## `sources/llvm-project/clang/test/Driver/aarch64-the.c`
Purpose: verifies optional `+the` handling on supported architecture levels and rejection on pre-v8 Arm. Important states are enabled, disabled via `nothe`, and absent by default. Risk/study: another feature-table/parser guard.

## `sources/llvm-project/clang/test/Driver/aarch64-thread-pointer.c`
Purpose: maps `-mtp=` values (`el0`, `tpidrro_el0`, `el1`, `el2`, `el3`) to corresponding AArch64 target features. Important output features are `+tpidrro-el0` and `+tpidr-el{1,2,3}`. Risk/study: driver-level ABI/runtime model configuration.

## `sources/llvm-project/clang/test/Driver/aarch64-thunderx2t99.c`
Purpose: CPU/tune mapping test for `thunderx2t99`, with `-mcpu` implying `+v8.1a` and `-mtune` not doing so. Includes endianness and precedence checks. Risk/study: combines CPU recognition with architecture implication.

## `sources/llvm-project/clang/test/Driver/aarch64-thunderx3t110.c`
Purpose: analogous test for `thunderx3t110`, where `-mcpu` implies `+v8.3a`. Integration mirrors the thunderx2 test. Risk/study: protects CPU feature metadata.

## `sources/llvm-project/clang/test/Driver/aarch64-toolchain-extra.c`
Purpose: POSIX-only toolchain discovery regression test using symlinked fake directory trees to ensure Clang finds linker, includes, crt objects, and runtime libraries relative to its own path when no GCC install is detected. Important artifacts are `aarch64-none-elf-ld`, `crt0.o`, `crtbegin.o`, library search paths, and grouped `-lgcc/-lc/-lgloss` linkage. Risk/study: high-value test for fallback bare-metal toolchain discovery behavior.
