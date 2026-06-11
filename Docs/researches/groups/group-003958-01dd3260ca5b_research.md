## `sources/bpf-next/lib/cpumask.c`
- Purpose: out-of-line `cpumask` helpers for allocation and CPU selection/distribution. It provides the non-inline pieces needed when `CONFIG_CPUMASK_OFFSTACK` is enabled and exports the common selection helpers.
- Key symbols: `alloc_cpumask_var_node()`, `alloc_bootmem_cpumask_var()`, `free_cpumask_var()`, `free_bootmem_cpumask_var()`, `cpumask_local_spread()`, `cpumask_any_and_distribute()`, `cpumask_any_distribute()`, per-CPU `distribute_cpu_mask_prev`. Dependencies include slab/memblock allocators, NUMA helpers, `cpu_online_mask`, and per-CPU accessors.
- Risks/study notes: `cpumask_local_spread()` wraps by `num_online_cpus()`, so callers always get some online CPU but pay topology-search cost. Distribution helpers intentionally skip CPU 0 on first use because `distribute_cpu_mask_prev` starts at 0 and selection uses “next-and-wrap”.

## `sources/bpf-next/lib/crc/Kconfig`
- Purpose: Kconfig surface for enabling CRC libraries, arch-optimized backends, KUnit coverage, and optional benchmarks.
- Key configuration: base tristates `CRC4/7/8/16/CCITT/ITU_T/T10DIF/CRC32/CRC64`; arch gates `CRC_T10DIF_ARCH`, `CRC32_ARCH`, `CRC64_ARCH`; umbrella `CRC_OPTIMIZATIONS`; tests `CRC_KUNIT_TEST`, `CRC_ENABLE_ALL_FOR_KUNIT`, `CRC_BENCHMARK`. `CRC32` selects `BITREVERSE`.
- Risks/study notes: arch optimizations are compiled only when both the CRC flavor and `CRC_OPTIMIZATIONS` are enabled; test coverage also depends on the corresponding algorithms being built. The defaults are architecture-specific, so behavior differs materially across targets.

## `sources/bpf-next/lib/crc/Makefile`
- Purpose: build graph for the CRC library, including generic objects, arch-specific accelerated objects, generated lookup tables, and test subdir integration.
- Key build logic: `obj-$(CONFIG_...)` maps each CRC flavor to objects; composite targets like `crc32.o`, `crc64.o`, `crc-t10dif.o` pull in main code plus optional arch objects. `hostprogs := gen_crc32table gen_crc64table` generate `crc32table.h` and `crc64table.h`, which are prerequisites of `crc32-main.o` and `crc64-main.o`.
- Risks/study notes: arch sources often rely on `-I$(src)/$(SRCARCH)` and special FPU flags (`crc64-neon-inner.o`), so build breakage can come from toolchain/ISA flag mismatches. Generated headers are part of the ABI of the generic implementations even though they are build-time artifacts.

## `sources/bpf-next/lib/crc/arm/crc-t10dif-core.S`
- Purpose: ARMv7/ARMv8 AArch32 NEON/PMULL implementation of CRC-T10DIF, with two entry points: full PMULL reduction to a `u16` and a p8-based fold path that emits a 16-byte intermediate.
- Key symbols: macros `pmull16x64_p8`, `pmull16x64_p64`, `fold_32_bytes`, `fold_16_bytes`, `crct10dif`; functions `crc_t10dif_pmull64`, `crc_t10dif_pmull8`; rodata fold constants and byte-shift tables. The code depends on `armv8-a` crypto/neon support and assumes `len >= 16`.
- Risks/study notes: correctness is sensitive to endian handling (`CPU_LE`, `vrev64`, `vswp`) and to the partial-tail path that re-partitions the final `16 + len` bytes. The p8 path does not directly return a CRC; callers must post-process the 16-byte folded buffer.

## `sources/bpf-next/lib/crc/arm/crc-t10dif.h`
- Purpose: ARM glue that selects between generic CRC-T10DIF and the ARM NEON/PMULL backends at runtime.
- Key symbols: static keys `have_neon`, `have_pmull`; threshold `CRC_T10DIF_PMULL_CHUNK_SIZE`; `crc_t10dif_arch()`; init hook `crc_t10dif_mod_init_arch()`. It depends on `may_use_simd()`, `scoped_ksimd()`, `elf_hwcap`, and `elf_hwcap2`.
- Risks/study notes: PMULL is used only for `length >= 16`; the NEON-only fallback needs `length > 16` because it emits a 16-byte folded block then runs `crc_t10dif_generic()` on it. Runtime capability detection is static-key based, so init ordering matters.

## `sources/bpf-next/lib/crc/arm/crc32-core.S`
- Purpose: ARM AArch32 accelerated CRC32/CRC32C assembly, combining ARMv8 CRC instructions for scalar updates and PMULL-based folding for large aligned little-endian buffers.
- Key symbols: constants blocks `.Lcrc32_constants` and `.Lcrc32c_constants`; `crc32_pmull_le`, `crc32c_pmull_le`, `crc32_armv8_le`, `crc32c_armv8_le`; macro `__crc32`. Dependencies include `.arch_extension crc`, NEON/crypto, and endian fixups through `ARM_BE8`.
- Risks/study notes: PMULL path assumes buffer lengths are rounded down to 16-byte multiples and large enough for folding logic; wrappers must align and split the buffer correctly. Scalar path has distinct aligned/unaligned and tail handlers, which are common places for off-by-one mistakes.

## `sources/bpf-next/lib/crc/arm/crc32.h`
- Purpose: ARM runtime dispatch for CRC32 and CRC32C, choosing between generic code, ARM CRC instructions, and PMULL acceleration.
- Key symbols: static keys `have_crc32`, `have_pmull`; `PMULL_MIN_LEN`; `crc32_le_scalar()`, `crc32_le_arch()`, `crc32c_scalar()`, `crc32c_arch()`, `crc32_mod_init_arch()`, `crc32_optimizations_arch()`. Depends on `HWCAP2_CRC32`, `HWCAP2_PMULL`, `may_use_simd()`, `round_down()`.
- Risks/study notes: PMULL path manually aligns `p` to 16 bytes by consuming a scalar prefix, then a scalar suffix handles leftovers. Big-endian CRC32 is explicitly not accelerated here.

## `sources/bpf-next/lib/crc/arm64/crc-t10dif-core.S`
- Purpose: arm64 ASIMD/PMULL CRC-T10DIF implementation, structurally similar to the ARM version but using AArch64 vector instructions and two entry points (`p8` and `p64`).
- Key symbols: local helper `__pmull_p8_16x64`, macro family `pmull16x64_*`, `crc_t10dif_pmull_p8`, `crc_t10dif_pmull_p64`, and rodata fold/Barrett constants. It assumes `len >= 16`.
- Risks/study notes: the algorithm relies on repeated folding from 128-byte windows down to 16 bytes, then Barrett reduction; the partial-segment path is subtle and table-driven. `crc_t10dif_pmull_p8` produces a folded 16-byte buffer, not the final `u16`.

## `sources/bpf-next/lib/crc/arm64/crc-t10dif.h`
- Purpose: arm64 runtime selector for CRC-T10DIF using ASIMD and PMULL features.
- Key symbols: static keys `have_asimd`, `have_pmull`; `crc_t10dif_arch()`; init hook `crc_t10dif_mod_init_arch()` using `cpu_have_named_feature(ASIMD/PMULL)`. It depends on `may_use_simd()` and `scoped_ksimd()`.
- Risks/study notes: like the ARM version, the ASIMD-without-PMULL path only applies for `length > 16` because it requires a final generic reduction over a 16-byte intermediate. Feature checks are CPU-feature based rather than HWCAP-based.

## `sources/bpf-next/lib/crc/arm64/crc32-core.S`
- Purpose: arm64 assembly implementations for CRC32/CRC32C in LE and BE modes plus 4-way interleaved PMULL-assisted reducers for large buffers.
- Key symbols: macro `__crc32` generates `crc32_le_arm64`, `crc32c_le_arm64`, `crc32_be_arm64`; macro `crc4way` generates `crc32c_le_arm64_4way`, `crc32_le_arm64_4way`, `crc32_be_arm64_4way`. Large rodata tables `.L0` and `.L1` hold fold coefficients.
- Risks/study notes: the 4-way path only works on lengths rounded in 64-byte blocks and depends on PMULL for stream combination, while the simple path handles all sizes. Endian conversion uses separate macros for bit and byte transforms, so BE correctness is instruction-order sensitive.

## `sources/bpf-next/lib/crc/arm64/crc32.h`
- Purpose: arm64 inline dispatch layer for CRC32/CRC32C/CRC32-BE, selecting generic, scalar CRC instructions, or 4-way PMULL code.
- Key symbols: `min_len = 1024`; `crc32_le_arch()`, `crc32c_arch()`, `crc32_be_arch()`, `crc32_optimizations_arch()`. It depends on `alternative_has_cap_likely(ARM64_HAS_CRC32)`, `cpu_have_named_feature(PMULL)`, `may_use_simd()`.
- Risks/study notes: the PMULL path is deliberately high-threshold and only processes `round_down(len, 64)` bytes, leaving the tail for scalar CRC instructions. Optimization reporting includes BE support on this arch, unlike several others.

## `sources/bpf-next/lib/crc/arm64/crc64-neon-inner.c`
- Purpose: arm64 C-intrinsics backend for NVMe CRC64 using PMULL-capable NEON operations over 16-byte chunks.
- Key symbols: constant arrays `fold_consts_val`, `bconsts_val`; helper intrinsics wrappers `pmull64()`, `pmull64_high()`, `pmull64_hi_lo()`; exported worker `crc64_nvme_arm64_c()`.
- Risks/study notes: the loop assumes chunks of 16 bytes and stops when `< 16` remain; callers must split tails correctly. Final reduction uses a specific Barrett formulation for the NVMe reflected polynomial, so constant integrity is essential.

## `sources/bpf-next/lib/crc/arm64/crc64.h`
- Purpose: arm64 dispatch for CRC64 NVMe, using the NEON/PMULL backend only for large enough buffers.
- Key symbols: `crc64_nvme_arm64_c()`, `crc64_nvme_arch()`, and `#define crc64_be_arch crc64_be_generic`. Dependencies are PMULL CPU feature checks, `may_use_simd()`, and generic CRC64 helpers.
- Risks/study notes: acceleration is only attempted for `len >= 128`, and only on the `len & ~15` chunk-aligned prefix. BE CRC64 is explicitly left generic.

## `sources/bpf-next/lib/crc/crc-ccitt.c`
- Purpose: generic CRC-CCITT implementation exporting both the 256-entry lookup table and the update routine.
- Key symbols: `crc_ccitt_table[256]`, `crc_ccitt()`, plus module metadata. It depends on the inline `crc_ccitt_byte()` helper from `<linux/crc-ccitt.h>`.
- Risks/study notes: polynomial interpretation is documented in comments and uses the reflected `0x8408` table form. This file is simple but table correctness is the whole implementation.

## `sources/bpf-next/lib/crc/crc-itu-t.c`
- Purpose: generic CRC-ITU-T V.41 implementation with a precomputed 256-entry table.
- Key symbols: `crc_itu_t_table[256]`, `crc_itu_t()`, module metadata. It relies on `crc_itu_t_byte()` from the public header.
- Risks/study notes: this is a big-endian/natural-bit-order CRC16 flavor distinct from CRC-CCITT and CRC-T10DIF despite similar width. Callers pass in the running CRC directly; no init/final XOR logic exists here.

## `sources/bpf-next/lib/crc/crc-t10dif-main.c`
- Purpose: generic CRC-T10DIF core plus optional inclusion of an arch-specific `crc-t10dif.h` backend and module init hook.
- Key symbols: `t10_dif_crc_table[256]`, `crc_t10dif_generic()`, `crc_t10dif_update()`, conditional `crc_t10dif_mod_init()`. `CONFIG_CRC_T10DIF_ARCH` controls inclusion of `$(SRCARCH)/crc-t10dif.h`.
- Risks/study notes: the generic algorithm is msb-first and shifts left; any arch backend must match that convention exactly. The arch hook is integrated via macro override (`#define crc_t10dif_arch ...`), so include order matters.

## `sources/bpf-next/lib/crc/crc16.c`
- Purpose: generic reflected CRC-16 implementation using a static table for polynomial `0x8005`.
- Key symbols: `crc16_table[256]`, `crc16()`, module metadata.
- Risks/study notes: update logic is little-endian/reflected (`crc >> 8`), unlike the T10DIF and ITU-T variants. The table is private, so only the function is exported.

## `sources/bpf-next/lib/crc/crc32-main.c`
- Purpose: generic CRC32/CRC32C core, table-driven base routines, optional arch override include, exported public APIs, and arch init hook.
- Key symbols: `crc32_le_base()`, `crc32_be_base()`, `crc32c_base()`, `crc32_le()`, `crc32_be()`, `crc32c()`, `crc32_optimizations()`. It includes generated `crc32table.h` and optionally `$(SRCARCH)/crc32.h`.
- Risks/study notes: arch acceleration is wired entirely through macro substitution, so the base routines must remain available to arch wrappers. `crc32table.h` is generated at build time, making the build scripts part of functional correctness.

## `sources/bpf-next/lib/crc/crc4.c`
- Purpose: tiny nibble-table CRC4 implementation over a caller-specified bit count.
- Key symbols: `crc4_tab[]`, `crc4()`, module metadata.
- Risks/study notes: `x &= (1ull << bits) - 1` is only safe for `bits < 64`; the file does not guard against `bits == 64`. The function left-aligns the logical bitstream into 4-bit chunks by rounding `bits` up to a nibble boundary.

## `sources/bpf-next/lib/crc/crc64-main.c`
- Purpose: generic CRC64 core for ECMA-182 (`crc64_be`) and NVMe (`crc64_nvme`), with optional arch override include and module init hook.
- Key symbols: `crc64_be_generic()`, `crc64_nvme_generic()`, `crc64_be()`, `crc64_nvme()`. It includes generated `crc64table.h` and optionally `$(SRCARCH)/crc64.h`.
- Risks/study notes: `crc64_nvme()` intentionally inverts CRC before and after calling the backend, so optimized backends must implement the uninverted inner update convention. BE and NVMe paths use different bit orders and different generated tables.

## `sources/bpf-next/lib/crc/crc7.c`
- Purpose: generic CRC7 update routine for an MSB-first, left-aligned-in-byte CRC7 representation.
- Key symbols: `crc7_be_syndrome_table[256]`, `crc7_be()`, module metadata.
- Risks/study notes: callers must remember the returned CRC is left-aligned in the byte, with bit 0 unused. The table embodies the polynomial `x^7 + x^3 + 1`.

## `sources/bpf-next/lib/crc/crc8.c`
- Purpose: generic CRC8 support, including runtime table-population helpers for MSB-first and LSB-first polynomials plus the update routine.
- Key symbols: `crc8_populate_msb()`, `crc8_populate_lsb()`, `crc8()`, module metadata.
- Risks/study notes: unlike the other CRC files, this one builds tables dynamically from a polynomial rather than embedding one static table. Behavior depends on whether callers supply a table generated in the same bit order as intended data processing.

## `sources/bpf-next/lib/crc/gen_crc32table.c`
- Purpose: host-side build tool that generates `crc32table.h` containing lookup tables for CRC32 LE, CRC32 BE, and CRC32C LE.
- Key symbols: `crc32init_le_generic()`, `crc32init_le()`, `crc32cinit_le()`, `crc32init_be()`, `output_table()`, `main()`. Dependencies include `crc32poly.h` and generated `autoconf.h`.
- Risks/study notes: this tool is part of the build contract for `crc32-main.c`; stale or wrong generated tables would silently change runtime results. `argc/argv` are unused, so the interface is fixed as a pure generator.

## `sources/bpf-next/lib/crc/gen_crc64table.c`
- Purpose: host-side generator for `crc64table.h`, producing ECMA-182 and NVMe CRC64 tables.
- Key symbols: `generate_reflected_crc64_table()`, `generate_crc64_table()`, `output_table()`, `print_crc64_tables()`, `main()`.
- Risks/study notes: the generator encodes the difference between reflected NVMe and non-reflected ECMA tables explicitly; this separation is crucial because the runtime implementations assume exact table polarity/order. Generated output also injects cacheline-alignment attributes.

## `sources/bpf-next/lib/crc/loongarch/crc32.h`
- Purpose: LoongArch inline CRC32/CRC32C backends using LoongArch `crc*` instructions when available.
- Key symbols: asm macros `_CRC32`, `CRC32`, `CRC32C`; static key `have_crc32`; `crc32_le_arch()`, `crc32c_arch()`, `crc32_mod_init_arch()`, `crc32_optimizations_arch()`. It depends on unaligned little-endian loads.
- Risks/study notes: only LE and CRC32C are accelerated; BE remains generic. The implementation processes 64/32/16/8-bit chunks opportunistically, so unaligned load helpers are part of correctness.

## `sources/bpf-next/lib/crc/mips/crc32.h`
- Purpose: MIPSr6 inline CRC32/CRC32C acceleration using optional CRC instructions, with compatibility for toolchains that may not know the mnemonics.
- Key symbols: `_ASM_SET_CRC` / `_ASM_UNSET_CRC` and `__CRC32` macro machinery; static key `have_crc32`; `crc32_le_arch()`, `crc32c_arch()`, `crc32_mod_init_arch()`, `crc32_optimizations_arch()`.
- Risks/study notes: the toolchain fallback emits raw encodings, so assembler support mismatches are a real maintenance risk. The code has separate 64-bit and 32-bit chunk loops based on `CONFIG_64BIT`.

## `sources/bpf-next/lib/crc/powerpc/crc-t10dif.h`
- Purpose: PowerPC glue for Altivec/VPMSUM-accelerated CRC-T10DIF.
- Key symbols: static key `have_vec_crypto`; worker `__crct10dif_vpmsum()`; `crc_t10dif_arch()`; init hook `crc_t10dif_mod_init_arch()`. It depends on Altivec enable/disable helpers, preemption/pagefault control, and CPU feature detection.
- Risks/study notes: the accelerated path requires alignment handling and only runs for sufficiently long buffers; prefixes/tails are handled by `crc_t10dif_generic()`. The code shifts the CRC into the high 16 bits before calling the asm worker and shifts it back after.

## `sources/bpf-next/lib/crc/powerpc/crc-vpmsum-template.S`
- Purpose: generic PowerPC assembly template implementing the VPMSUM-based CRC reduction pipeline; specialized by includers that define constants and `CRC_FUNCTION_NAME`.
- Key mechanics: processes aligned 16-byte multiples, reduces large buffers in 8 parallel streams to 1024 bits, then to 64 bits, then uses Barrett reduction. It conditionally byteswaps input via `BYTESWAP_DATA` and supports reflected/non-reflected CRCs with `REFLECT`.
- Risks/study notes: this is the algorithmic core for both CRC32C and CRC-T10DIF PowerPC backends, so constant tables must match the template’s polynomial/order assumptions exactly. It saves/restores many nonvolatile VMX registers, making ABI discipline critical.

## `sources/bpf-next/lib/crc/powerpc/crc32.h`
- Purpose: PowerPC runtime dispatch for CRC32C using VPMSUM; CRC32 LE/BE stay generic.
- Key symbols: static key `have_vec_crypto`; worker `__crc32c_vpmsum()`; `crc32c_arch()`; init hook `crc32_mod_init_arch()`; `crc32_optimizations_arch()`.
- Risks/study notes: accelerated use requires buffer alignment correction, Altivec enablement, and explicit preempt/pagefault suppression. Optimization reporting exposes only `CRC32C_OPTIMIZATION`, reflecting the lack of PowerPC CRC32/BE fast paths in this subset.

## `sources/bpf-next/lib/crc/powerpc/crc32c-vpmsum_asm.S`
- Purpose: PowerPC CRC32C specialization of the VPMSUM template, supplying the reflected CRC32C constants and naming the generated function `__crc32c_vpmsum`.
- Key symbols: `.byteswap_constant`, large `.constants` and `.short_constants` tables, `.barrett_constants`, `#define REFLECT`, `#define CRC_FUNCTION_NAME __crc32c_vpmsum`.
- Risks/study notes: the file itself is mostly data plus template inclusion; correctness hinges on the constant tables matching the template’s reduction schedule. Any change in the template’s fold geometry would require regenerating these constants.

## `sources/bpf-next/lib/crc/powerpc/crct10dif-vpmsum_asm.S`
- Purpose: PowerPC CRC-T10DIF specialization of the VPMSUM template, with non-reflected constants and generated function `__crct10dif_vpmsum`.
- Key symbols: `.constants`, `.short_constants`, `.barrett_constants`, `#define CRC_FUNCTION_NAME __crct10dif_vpmsum`.
- Risks/study notes: unlike the CRC32C specialization, this one omits `REFLECT`, so byte/order assumptions differ materially. The surrounding C glue also shifts the CRC into/out of the upper bits, so the asm contract is narrower than a plain `u16` API.

## `sources/bpf-next/lib/crc/riscv/crc-clmul-consts.h`
- Purpose: shared RISC-V Zbc carryless-multiply constants for CRC16, CRC32, CRC32C, CRC64 ECMA, and CRC64 NVMe.
- Key symbols: `struct crc_clmul_consts` plus per-polynomial static constant instances, split by `CONFIG_64BIT` where needed.
- Risks/study notes: these constants are consumed by the generic CLMUL template and encode both fold-across-2-longs and Barrett-reduction parameters. Width-dependent values mean 32-bit and 64-bit kernels exercise different constant sets.

## `sources/bpf-next/lib/crc/riscv/crc-clmul-template.h`
- Purpose: generic C template that generates RISC-V Zbc-optimized CRC functions for multiple widths and bit orders.
- Key symbols: helpers `clmul()`, `clmulh()`, `clmulr()`, `crc_clmul_prep()`, `crc_clmul_long()`, `crc_clmul_update_long()`, `crc_clmul_update_partial()`, and the public worker `crc_clmul()`. Template parameters are `crc_t` and `LSB_CRC`.
- Risks/study notes: this template assumes `sizeof(crc_t) <= sizeof(unsigned long)` and uses explicit alignment handling plus a 2-long folding loop. The Barrett math differs between LSB and MSB CRCs, so the constant interpretation is order-sensitive.

## `sources/bpf-next/lib/crc/riscv/crc-clmul.h`
- Purpose: common declarations for the RISC-V CLMUL-generated CRC helpers.
- Key symbols: prototypes for `crc16_msb_clmul`, `crc32_msb_clmul`, `crc32_lsb_clmul`, and 64-bit-only `crc64_msb_clmul` / `crc64_lsb_clmul`.
- Risks/study notes: this header is the contract tying together the constants header, the template-generated C translation units, and the arch dispatch headers.

## `sources/bpf-next/lib/crc/riscv/crc-t10dif.h`
- Purpose: RISC-V runtime dispatch for CRC-T10DIF using Zbc carryless multiplication when available.
- Key symbols: `crc_t10dif_arch()` and dependency on `crc16_msb_clmul()` with `crc16_msb_0x8bb7_consts`. Feature check uses `riscv_has_extension_likely(RISCV_ISA_EXT_ZBC)`.
- Risks/study notes: there is no additional length threshold or SIMD gating here; the arch path is selected solely on ISA support. The backend must match the generic msb-first T10DIF convention.

## `sources/bpf-next/lib/crc/riscv/crc16_msb.c`
- Purpose: template instantiation for RISC-V Zbc accelerated MSB-first CRC16.
- Key symbols: `typedef u16 crc_t`, `#define LSB_CRC 0`, inclusion of `crc-clmul-template.h`, exported `crc16_msb_clmul()`.
- Risks/study notes: almost all logic lives in the template, so this file’s main role is selecting width and bit order. Bugs here are usually template-parameter mismatches rather than local logic.

## `sources/bpf-next/lib/crc/riscv/crc32.h`
- Purpose: RISC-V dispatch for CRC32 LE, CRC32 BE, and CRC32C using Zbc CLMUL backends.
- Key symbols: `crc32_le_arch()`, `crc32_be_arch()`, `crc32c_arch()`, `crc32_optimizations_arch()`, each mapping to the correct constant set.
- Risks/study notes: unlike many other arch headers, this one accelerates both LE and BE CRC32. Feature checks are inline and repeated per call, not static-key initialized.

## `sources/bpf-next/lib/crc/riscv/crc32_lsb.c`
- Purpose: template instantiation for RISC-V Zbc accelerated LSB-first CRC32/CRC32C-style logic.
- Key symbols: `typedef u32 crc_t`, `#define LSB_CRC 1`, exported `crc32_lsb_clmul()`.
- Risks/study notes: the same generated function can be used with different constant sets, so caller-provided `consts` selects CRC32 vs CRC32C behavior.

## `sources/bpf-next/lib/crc/riscv/crc32_msb.c`
- Purpose: template instantiation for RISC-V Zbc accelerated MSB-first CRC32.
- Key symbols: `typedef u32 crc_t`, `#define LSB_CRC 0`, exported `crc32_msb_clmul()`.
- Risks/study notes: this backend exists specifically for BE-style CRC32, so mixing it with reflected constants would be incorrect.

## `sources/bpf-next/lib/crc/riscv/crc64.h`
- Purpose: RISC-V dispatch for CRC64 ECMA and CRC64 NVMe using Zbc CLMUL helpers.
- Key symbols: `crc64_be_arch()` -> `crc64_msb_clmul()`, `crc64_nvme_arch()` -> `crc64_lsb_clmul()`, plus fallback to generic helpers.
- Risks/study notes: only 64-bit kernels get the underlying constant objects and function declarations, matching the `#ifdef CONFIG_64BIT` structure in the shared headers.

## `sources/bpf-next/lib/crc/riscv/crc64_lsb.c`
- Purpose: template instantiation for RISC-V Zbc accelerated LSB-first CRC64, used by the NVMe flavor.
- Key symbols: `typedef u64 crc_t`, `#define LSB_CRC 1`, exported `crc64_lsb_clmul()`.
- Risks/study notes: logic is template-derived; the important study point is that NVMe CRC64 uses reflected bit order here, matching `crc64_nvme_generic()`.

## `sources/bpf-next/lib/crc/riscv/crc64_msb.c`
- Purpose: template instantiation for RISC-V Zbc accelerated MSB-first CRC64, used by the ECMA flavor.
- Key symbols: `typedef u64 crc_t`, `#define LSB_CRC 0`, exported `crc64_msb_clmul()`.
- Risks/study notes: this is the natural-order counterpart to the NVMe/reflected implementation and must be paired with the ECMA polynomial constants.

## `sources/bpf-next/lib/crc/s390/crc32-vx.h`
- Purpose: small interface header declaring the s390 vector-accelerated CRC32 workers.
- Key symbols: `crc32_be_vgfm_16()`, `crc32_le_vgfm_16()`, `crc32c_le_vgfm_16()`.
- Risks/study notes: these helpers are low-level and assume callers already enforced minimum length and alignment strategy.

## `sources/bpf-next/lib/crc/s390/crc32.h`
- Purpose: s390 dispatch layer that chooses between generic CRC routines and Vector Extension Facility (VX) workers.
- Key symbols: `DEFINE_CRC32_VX` macro, instantiated as `crc32_le_arch`, `crc32_be_arch`, `crc32c_arch`; `crc32_optimizations_arch()`. Dependencies include `cpu_has_vx()`, `kernel_fpu_begin/end`, and stack VX state storage.
- Risks/study notes: acceleration requires at least `VX_MIN_LEN + VX_ALIGN_MASK` and uses explicit prealignment to 16 bytes. All three variants share the same wrapper pattern, reducing duplication but coupling behavior tightly.

## `sources/bpf-next/lib/crc/s390/crc32be-vx.c`
- Purpose: s390 VX implementation of big-endian CRC32 using vector Galois-field multiply instructions.
- Key symbols: constant register assignments, `constants_CRC_32_BE[]`, and worker `crc32_be_vgfm_16()`.
- Risks/study notes: the algorithm processes 64-byte chunks in four parallel vector registers, then folds to 128, 96, 64, and finally applies Barrett reduction. The constants encode specific polynomial-domain assumptions; BE and LE files are not interchangeable.

## `sources/bpf-next/lib/crc/s390/crc32le-vx.c`
- Purpose: s390 VX implementation shared by reflected CRC32 and CRC32C, parameterized by a constants table.
- Key symbols: `constants_CRC_32_LE[]`, `constants_CRC_32C_LE[]`, helper `crc32_le_vgfm_generic()`, wrappers `crc32_le_vgfm_16()` and `crc32c_le_vgfm_16()`.
- Risks/study notes: input bytes are permuted from BE load order into LE/reflected processing order before folding. The shared generic worker reduces duplication but makes constant-table correctness even more central.

## `sources/bpf-next/lib/crc/sparc/crc32.h`
- Purpose: sparc64 dispatch for CRC32C using the dedicated CRC32C opcode; CRC32 LE/BE remain generic.
- Key symbols: static key `have_crc32c_opcode`; worker `crc32c_sparc64()`; `crc32c_arch()`; init hook `crc32_mod_init_arch()`; optimization reporter.
- Risks/study notes: the fast path requires 8-byte alignment, so prefixes and tails are handled by `crc32c_base()`. Init checks both ELF HWCAP crypto support and ASR26 `CFR_CRC32C`, then logs the optimization choice.

## `sources/bpf-next/lib/crc/sparc/crc32c_asm.S`
- Purpose: sparc64 assembly loop that applies the CRC32C instruction over 8-byte chunks.
- Key symbols: `crc32c_sparc64`, `VISEntryHalf`/`VISExitHalf`, `CRC32C(0,2,0)`.
- Risks/study notes: the worker assumes the buffer is already 8-byte aligned and length is a multiple of 8; the C wrapper enforces that contract.

## `sources/bpf-next/lib/crc/tests/Makefile`
- Purpose: hooks CRC KUnit tests into the build when `CONFIG_CRC_KUNIT_TEST` is enabled.
- Key symbols: `obj-$(CONFIG_CRC_KUNIT_TEST) += crc_kunit.o`.
- Risks/study notes: test enablement is entirely config-driven; there is no standalone host/test harness here.

## `sources/bpf-next/lib/crc/tests/crc_kunit.c`
- Purpose: randomized KUnit verification and optional benchmarking for CRC7, CRC16, CRC-T10DIF, CRC32/CRC32C, and CRC64 variants.
- Key symbols: `struct crc_variant`, reference implementation `crc_ref()`, suite lifecycle `crc_suite_init/exit()`, randomized `crc_test()`, interrupt-context checker `crc_interrupt_context_test()`, benchmark helper `crc_benchmark()`, and per-algorithm wrapper/test/benchmark cases.
- Risks/study notes: tests intentionally allocate with `vmalloc()` and a guard page to catch overreads, including in assembly backends. The suite validates both functional correctness and concurrent use across task/softirq/hardirq contexts, which is especially relevant for SIMD/static-key optimized paths.

## `sources/bpf-next/lib/crc/x86/crc-pclmul-consts.h`
- Purpose: generated constant tables for x86 PCLMUL/VPCLMUL CRC implementations for CRC16 T10DIF, CRC32, CRC32C, CRC64 ECMA, and CRC64 NVMe.
- Key symbols: one packed struct per polynomial containing fold constants for multiple fold distances, shuffle tables, optional byte-swap masks, and Barrett constants.
- Risks/study notes: these tables are tightly coupled to the folding template and vector lane conventions (`HI64_TERMS`/`LO64_TERMS`). Any mismatch between constant generation and template math would silently corrupt all accelerated results.

## `sources/bpf-next/lib/crc/x86/crc-pclmul-template.S`
- Purpose: master x86 assembly template that generates SSE/AVX2/AVX-512 PCLMUL CRC functions for different widths and bit orders.
- Key symbols: helper macros `_cond_vex`, `_vbroadcast`, `_load_data`, `_fold_vec`, `_fold_vec_mem`, `_crc_pclmul`, and `DEFINE_CRC_PCLMUL_FUNCS`. It handles reduction from large vector batches down to a final CRC via Barrett reduction.
- Risks/study notes: this is the densest algorithmic file in the subset; it combines ISA selection, endian-specific byte reflection, fold-distance constants, and width-specific extraction. It assumes input `len >= 16` and relies on callers for FPU/SIMD context management.

## `sources/bpf-next/lib/crc/x86/crc-pclmul-template.h`
- Purpose: x86 C-side declarations and dispatch helpers for the template-generated PCLMUL CRC functions.
- Key symbols: `DECLARE_CRC_PCLMUL_FUNCS`, static call definition, feature probes `have_vpclmul()` and `have_avx512()`, and dispatch macro `CRC_PCLMUL(...)`.
- Risks/study notes: the macro centralizes the policy that accelerated PCLMUL paths require at least 16 bytes and `irq_fpu_usable()`. Static-call indirection means init code can switch between SSE, AVX2, and AVX-512 implementations without changing call sites.

## `sources/bpf-next/lib/crc/x86/crc-t10dif.h`
- Purpose: x86 runtime dispatch for CRC-T10DIF using PCLMUL/VPCLMUL implementations.
- Key symbols: static key `have_pclmulqdq`; `DECLARE_CRC_PCLMUL_FUNCS(crc16_msb, u16)`; `crc_t10dif_arch()`; init hook `crc_t10dif_mod_init_arch()`.
- Risks/study notes: init upgrades the static call to AVX2 or AVX-512 variants when available, but only after confirming `PCLMULQDQ`. Fallback is always `crc_t10dif_generic()`.

## `sources/bpf-next/lib/crc/x86/crc16-msb-pclmul.S`
- Purpose: trivial instantiation of the x86 PCLMUL template for 16-bit MSB-first CRCs, i.e. CRC-T10DIF.
- Key symbols: inclusion of `crc-pclmul-template.S` and `DEFINE_CRC_PCLMUL_FUNCS(crc16_msb, 16, 0)`.
- Risks/study notes: all meaningful behavior is inherited from the template and generated constants; this file is effectively a binding layer.

## `sources/bpf-next/lib/crc/x86/crc32-pclmul.S`
- Purpose: trivial instantiation of the x86 PCLMUL template for 32-bit LSB-first CRCs.
- Key symbols: `DEFINE_CRC_PCLMUL_FUNCS(crc32_lsb, 32, 1)`.
- Risks/study notes: this code generation serves both CRC32 LE and CRC32C, depending on which constant table the caller passes.

## `sources/bpf-next/lib/crc/x86/crc32.h`
- Purpose: x86 dispatch for CRC32 LE and CRC32C using hardware CRC32 instructions, PCLMUL, and optionally VPCLMUL AVX-512.
- Key symbols: static keys `have_crc32`, `have_pclmulqdq`, `have_vpclmul_avx512`; `crc32_le_arch()`, `crc32c_arch()`, `crc32_mod_init_arch()`, `crc32_optimizations_arch()`, plus `crc32c_x86_3way()` and inline scalar CRC32 instruction loop.
- Risks/study notes: CRC32 LE uses the generic PCLMUL dispatcher, while CRC32C has a more complex policy: scalar CRC32 instructions for short/unsuitable contexts, 3-way or AVX-512 PCLMUL for long x86_64 inputs. BE CRC32 is not accelerated on x86 in this subset.
