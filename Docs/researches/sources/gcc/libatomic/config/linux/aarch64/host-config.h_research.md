# Research: sources/gcc/libatomic/config/linux/aarch64/host-config.h

## Purpose
Defines Linux AArch64 ifunc selection policy and feature probes for libatomic, especially for deciding which 128-bit atomic implementation variant from `atomic_16.S` should be used at runtime.

## Important APIs/Data Structures
- `__ifunc_arg_t` mirrors the SysV ABI resolver argument layout and carries `_hwcap` through `_hwcap4`.
- `IFUNC_NCOND`, `IFUNC_COND_1`, and `IFUNC_COND_2` are set differently depending on whether the importing file is a CAS, load/store, or exchange/fetch-op implementation.
- `has_lse2`, `has_lse128`, and `has_rcpc3` encapsulate runtime detection using HWCAP bits and, when necessary, system register reads.
- `HWCAP_ATOMICS`, `HWCAP_CPUID`, `HWCAP_USCAT`, `HWCAP2_LRCPC3`, and `HWCAP2_LSE128` define the feature space being tested.

## Control Flow
When `HAVE_IFUNC` is enabled, the header first categorizes the importing atomic family via `LAT_CAS_N`, `LAT_LOAD_N`, `LAT_STORE_N`, `LAT_EXCH_N`, `LAT_FIOR_N`, or `LAT_FAND_N`. For `N == 16`, that category determines how many ifunc alternatives exist and which condition macros they use. `has_lse2` prefers `HWCAP_USCAT`, then falls back to reading `midr_el1` for a specific Neoverse N1 allowance; `has_lse128` and `has_rcpc3` prefer resolver-supplied HWCAP2 bits when available and otherwise read `ID_AA64ISAR0_EL1` or `ID_AA64ISAR1_EL1`. Outside the ifunc block, the header marks all 16-byte operations as `DONE` and forces `IFUNC_ALT 1` in non-ifunc builds so the assembly file owns the implementation.

## Dependencies
- `<sys/auxv.h>` and Linux ELF HWCAP conventions.
- AArch64 system registers `midr_el1`, `ID_AA64ISAR0_EL1`, and `ID_AA64ISAR1_EL1`.
- The including source’s `LAT_*` macro to indicate which atomic operation family is being built.
- `atomic_16.S`, which provides the alternate implementations selected by these macros.

## Integration Points
This header is the dispatch companion to `config/linux/aarch64/atomic_16.S`. Generic libatomic sources include it indirectly while compiling size-specialized entry points; the resulting `IFUNC_*` macros drive symbol resolver generation elsewhere in libatomic. It also ensures that no generic C fallback tries to implement `N == 16` on Linux AArch64.

## Risks
Feature detection mixes auxv data, resolver arguments, and privileged-looking system register reads, so correctness depends on the kernel’s promise that those reads are legal in the given execution environment. The Neoverse N1 special case in `has_lse2` is a targeted compatibility hack and could age poorly as more cores expose partial feature combinations. Because the header behavior changes based on the including file’s `LAT_*` macro, audits have to reason about multiple compile-time personalities for the same file.

## Test/Build Signals
Successful 16-byte AArch64 builds should never fall through to generic C implementations. Relevant runtime signals are ifunc resolver tests on hardware exposing only LSE, only LSE2, LSE128, or LRCPC3, plus negative coverage where HWCAP bits are absent and the baseline exclusive-loop implementation remains selected.
