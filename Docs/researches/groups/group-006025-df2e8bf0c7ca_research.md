## `sources/llvm-project/clang/test/Preprocessor/init-mips.c`
- Purpose: exhaustive Clang preprocessor regression test for MIPS target predefined macros across endianness, ABI, CPU revision, floating-point mode, and selected OS PIC conventions.
- Important symbols/configuration: checks `mips`/`mipsel`/`mips64` triples; o32 vs `-target-abi n32` vs n64 via `_ABIO32`, `_ABIN32`, `_ABI64`, `_MIPS_SIM`, `_LP64`, `_ILP32`; ISA/CPU macros such as `_MIPS_ARCH*`, `_MIPS_ISA*`, `__mips_isa_rev`; FP/config macros such as `__mips_fpr`, `_MIPS_FPSET`, `_MIPS_SPFPSET`, `__mips_hard_float`, `__mips_soft_float`, `__mips_single_float`, `__mips_nan2008`, `__mips_abs2008`; feature macros for `mips16`, `micromips`, DSP, MSA, `nomadd4`; OS-specific `__ABICALLS__` behavior for NetBSD/FreeBSD/OpenBSD.
- Dependencies: uses `%clang_cc1 -E -dM` and `FileCheck`; behavior is driven entirely by target triple, `-target-cpu`, `-target-abi`, `-target-feature`, relocation model, and language mode.
- Integration role: validates Clang `TargetInfo`/driver macro emission that libc headers, assembly conditionals, and ABI-sensitive source depend on.
- Risks: very brittle to intentional ABI/default changes; many literal numeric/type expectations mean small backend policy shifts cause wide diffs; error-path checks for invalid `fpxx` usage are easy to break when feature validation changes.
- Study notes: the file is most useful as a matrix reference: o32 defaults to 32-bit pointers and 8-byte `long double`, n32 keeps 32-bit pointers with 16-byte `long double`, n64 switches to LP64; `__mips_fpr` and `_MIPS_SPFPSET` encode subtle FP ABI state; R6 defaults also imply `__mips_nan2008`.

## `sources/llvm-project/clang/test/Preprocessor/init-ppc.c`
- Purpose: regression coverage for 32-bit PowerPC predefined macros across generic bare-metal, CPU-specific `603e`, AIX versioning, Linux/OpenBSD, SPE/soft-float, and selected language-mode switches.
- Important symbols/configuration: checks architecture macros like `_ARCH_PPC`, `_ARCH_603`, `_ARCH_603E`, `_ARCH_PPCGR`; big-endian identity; type-model macros and widths; PPC-specific long-double behavior (`__LONGDOUBLE128`, `__LONG_DOUBLE_128__`) on generic/Linux targets; AIX-specific platform macros such as `_AIX*`, `_POWER`, `_IBMR2`, `__HOS_AIX__`, `__TOS_AIX__`; C++ `_WCHAR_T`; `_THREAD_SAFE` under `-pthread`; `__STDC_NO_ATOMICS__` and `__STDC_NO_THREADS__` for newer C modes on AIX; feature macros `__SPE__`, `__NO_FPRS__`, `__NO_LWSYNC__`, `__RSQRTE__`, `__RSQRTEF__`, `_SOFT_FLOAT`, `_SOFT_DOUBLE`.
- Dependencies: `%clang_cc1`, `FileCheck`, target triples for bare-metal/AIX/Linux/OpenBSD, and flags like `-fno-signed-char`, `-pthread`, `-mlong-double-64`, `-target-feature`.
- Integration role: guards PPC target macro contracts used by system headers and low-level runtime code, especially where AIX and Linux diverge.
- Risks: mixes many OS-specific ABI rules in one file, so platform changes can create noisy failures; AIX and Linux differ sharply in `long double`, `wchar_t`, and pointer-related typedef macros; negative checks around `_WCHAR_T` and `_THREAD_SAFE` are easy to overlook.
- Study notes: AIX is the main outlier here: 32-bit AIX keeps `_ARCH_PPC64`, uses 8-byte `long double`, and has 16-bit unsigned `wchar_t`; generic/Linux PPC keep 16-byte long double and 32-bit `wchar_t`.

## `sources/llvm-project/clang/test/Preprocessor/init-ppc64.c`
- Purpose: broad PPC64/PPC64LE macro regression suite covering endianness, CPU generations, ELFv1/ELFv2 ABI selection, AIX/Linux target differences, and optional features like MMA, ROP protection, float128, rsqrt, and soft-float.
- Important symbols/configuration: validates `_ARCH_*` ladder from `630`/`pwr4` through `power11` and `future`; checks `_LP64`, `_CALL_ELF`, `_CALL_LINUX`, `_LITTLE_ENDIAN`, `__PPC64__`, `__powerpc64__`; feature macros `__MMA__`, `__PCREL__`, `__ROP_PROTECT__`, `__FLOAT128__`, `__RSQRTE__`, `__RSQRTEF__`, `_SOFT_FLOAT`, `_SOFT_DOUBLE`, `__NO_FPRS__`; verifies that `ppc64le` defaults align with ELFv2 and effectively power8-era macro sets.
- Dependencies: `%clang_cc1`, `FileCheck`, many target triples, `-target-cpu`, `-target-abi`, and `-target-feature`; C and C++ modes are both sampled.
- Integration role: protects ABI-visible frontend macro behavior for PowerPC64 system headers, libc/libstdc++, assembly stubs, and platform runtime code across Linux, FreeBSD/OpenBSD, and AIX.
- Risks: this is a dense compatibility matrix, so any default CPU/ABI policy change can invalidate many checks; AIX vs Linux type-model differences and ELFv1/v2 selection are especially sensitive; default `ppc64le` assumptions are encoded directly.
- Study notes: the useful anchors are `_CALL_ELF 1` vs `2`, Linux vs AIX `long double` behavior, and the monotonic `_ARCH_PWR*` accumulation per CPU generation; `future` intentionally inherits up through power11 plus `_ARCH_PWR_FUTURE`.

## `sources/llvm-project/clang/test/Preprocessor/init-riscv.c`
- Purpose: minimal smoke test for RISC-V cacheline-related predefined macros.
- Important symbols/configuration: checks only `__GCC_CONSTRUCTIVE_SIZE` and `__GCC_DESTRUCTIVE_SIZE`, both expected as `64` for `riscv32` and `riscv64`.
- Dependencies: `%clang_cc1 -E -dM` plus `FileCheck`, parameterized solely by `-triple=riscv32` or `riscv64`.
- Integration role: ensures Clang exposes these GCC-compatible constants for code using cacheline-size heuristics.
- Risks: coverage is extremely narrow; changes to other RISC-V predefined macros would not be caught here.
- Study notes: this file is a good example of a single-purpose target test rather than a full ABI snapshot.

## `sources/llvm-project/clang/test/Preprocessor/init-s390x.c`
- Purpose: regression test for s390x predefined macros on generic bare-metal-like triples and z/OS-specific triples.
- Important symbols/configuration: generic section checks 64-bit widths via `__POINTER_WIDTH__`, `__SIZEOF_LONG__`, `__INT64_TYPE__`, quad-precision `long double` constants, `__NO_INLINE__`, and architecture markers `__s390__`/`__s390x__`; z/OS section checks platform/compiler environment macros such as `__370__`, `__64BIT__`, `__MVS__`, `__XPLINK__`, `__THW_BIG_ENDIAN__`, `_LONG_LONG`, plus C++-mode `__wchar_t`.
- Dependencies: `%clang_cc1`, `FileCheck`, bare-metal vs `s390x-none-zos` triples, and language mode (`c++`, `gnu++14`).
- Integration role: protects platform identity and ABI macro contracts needed by z/Architecture headers and z/OS compatibility layers.
- Risks: the generic and z/OS environments are very different but share one file; z/OS checks mostly assert presence of vendor macros and could miss type-layout regressions outside the sampled set.
- Study notes: unlike some other 64-bit targets, the generic block does not key on `__LP64__`; it proves the data model through width/size macros instead. z/OS coverage is mostly about environment branding rather than full type tables.

## `sources/llvm-project/clang/test/Preprocessor/init-serenityos.c`
- Purpose: tiny OS identity test for SerenityOS target predefines.
- Important symbols/configuration: verifies `x86_64-unknown-serenity` defines `__serenity__` and `__unix__`.
- Dependencies: `%clang_cc1 -E -dM` and `FileCheck` on a single triple.
- Integration role: ensures Serenity-targeted code can gate on the expected OS macros.
- Risks: only OS-branding is covered; ABI/type-model regressions for Serenity would not be detected here.
- Study notes: this is a pure presence test, useful as a template for adding new OS identity macros.

## `sources/llvm-project/clang/test/Preprocessor/init-v7k-compat.c`
- Purpose: compatibility test asserting that `arm64_32-apple-ios7.0` and `thumbv7k-apple-watchos2.0` expose the same core ABI-relevant predefined macros.
- Important symbols/configuration: checks absence of `_LP64` and big-endian markers; confirms 32-bit pointer/`long` model via `__POINTER_WIDTH__`, `__SIZEOF_POINTER__`, `__SIZEOF_LONG__`, `__INTPTR_TYPE__`, `__SIZE_TYPE__`; validates standard integer/float limits and Darwin-specific `__USER_LABEL_PREFIX__ _`.
- Dependencies: `%clang_cc1 -E -dM -ffreestanding` with two different Apple triples, both matched through a single `CHECK` prefix.
- Integration role: guards source compatibility for headers/runtime code shared between watchOS `thumbv7k` and `arm64_32` by pinning their common macro surface.
- Risks: because both triples share one expectation set, intentional divergence would require restructuring the test; it only verifies common ABI-facing macros, not architecture-specific ones.
- Study notes: the main takeaway is that `arm64_32` is intentionally treated like a 32-bit C data model despite being ARM64-family.

## `sources/llvm-project/clang/test/Preprocessor/init-ve.c`
- Purpose: comprehensive predefined-macro snapshot for NEC Aurora VE in hosted, freestanding, and C++ modes.
- Important symbols/configuration: checks LP64 little-endian model, `__NEC__`, `__ve__`, Linux/Unix macros, 16-byte `long double` with IEEE quad constants, unsigned `wchar_t`/`wint_t`, extensive `printf`/`scanf` format helper macros, and negative defaults such as no `__FAST_MATH__`, `__OPTIMIZE__`, `__VECTOR__`, or PPC-style long-double markers; mode-specific checks include `__STDC_HOSTED__` and `__STDCPP_DEFAULT_NEW_ALIGNMENT__`.
- Dependencies: `%clang_cc1`, `FileCheck`, `-triple=ve`, `-ffreestanding`, and `-x c++`.
- Integration role: serves as the ABI/reference snapshot for VE target macro emission, especially for libc headers and portability layers relying on GCC-compatible width/format macros.
- Risks: very literal and wide-ranging, so any frontend default change can cause broad churn; mixing hosted/freestanding and C++ in one file increases maintenance surface.
- Study notes: this file is unusually rich in `__*FMT*__` macros; it also shows VE uses quad `long double` without defining `__LONGDOUBLE128`/`__LONG_DOUBLE_128__`, which matters when comparing it to PPC-family tests.
