## `sources/bpf-next/arch/arm64/crypto/aes-neonbs-core.S`
- Purpose: ARM64 NEON bit-sliced AES implementation for 8-way parallel ECB/CBC-decrypt/CTR/XTS paths plus key conversion. It depends on `linux/linkage.h`, `linux/cfi_types.h`, and `asm/assembler.h`, and exposes assembly entry points consumed by the glue layer.
- Important symbols: macro stack is the core design: `sbox`/`inv_sbox`, `bitslice`, `mix_cols`/`inv_mix_cols`, `enc_next_rk`/`dec_next_rk`, and per-mode helpers like `__ecb_crypt`, `__xts_crypt`, `next_ctr`. Constants `M0*`, `SR*`, `ISR*` drive byte permutations. Risks/study notes: heavy register reuse and lane reordering make correctness fragile; CBC encrypt intentionally falls back elsewhere, while CTR/XTS/CBC tails rely on mask/partial-block logic that is easy to misread without following output register orderings (`v0,v1,v4,...`).

## `sources/bpf-next/arch/arm64/crypto/aes-neonbs-glue.c`
- Purpose: Linux crypto API registration and request-walk glue for the bit-sliced AES backend. It wires assembly routines into `skcipher` algorithms for `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, and `xts(aes)`, with `scoped_ksimd()` guarding SIMD use.
- Important symbols/config: `aesbs_ctx`, `aesbs_cbc_ctr_ctx`, `aesbs_xts_ctx`; `aesbs_setkey`, `aesbs_cbc_ctr_setkey`, `aesbs_xts_setkey`; algorithm table `aes_algs[]`; init gate `cpu_have_named_feature(ASIMD)`. Risks/study notes: CBC encrypt and CTR/XTS tails deliberately fall back to non-bitsliced NEON helpers (`neon_aes_*`), so behavior is split across implementations; block rounding to 8-way chunks and XTS ciphertext-stealing subrequests are the main integration subtleties.

## `sources/bpf-next/arch/arm64/crypto/ghash-ce-core.S`
- Purpose: ARMv8 Crypto Extensions AES-GCM fast path: PMULL-based GHASH plus 4-way AES-CTR encrypt/decrypt and tag generation/verification. It is a low-level backend for the C AEAD glue.
- Important symbols: `pmull_ghash_update_p64`, `pmull_gcm_encrypt`, `pmull_gcm_decrypt`, and locals `pmull_gcm_ghash_4x`, `pmull_gcm_enc_4x`; macros `__pmull_pre_p64`, `__pmull_reduce_p64`, `enc_block`, `pmull_gcm_do_crypt`. Dependencies include PMULL/AES instructions and `.Lpermute_table` for short-tail packing. Risks/study notes: decryption authenticates before plaintext store ordering is complete inside the fused loop, so follow control flow carefully; short-input handling intentionally performs overlapping/possibly pre-start loads, and the comment makes that ABI assumption explicit.

## `sources/bpf-next/arch/arm64/crypto/ghash-ce-glue.c`
- Purpose: Registers `gcm(aes)` and `rfc4106(gcm(aes))` AEADs backed by the PMULL/AES assembly core. It handles key setup, GHASH subkey table generation, AAD hashing, scatterwalk traversal, and tag copy/compare.
- Important symbols/config: `arm_ghash_key`, `gcm_aes_ctx`, `ghash_reflect`, `gcm_aes_setkey`, `gcm_encrypt`, `gcm_decrypt`, RFC4106 helpers, and `gcm_aes_algs[]`. Feature gating requires `ASIMD` and `PMULL`; AES key schedule uses `aes_prepareenckey`. Risks/study notes: GHASH table derivation is manual and endian-sensitive; decrypt returns `-EBADMSG` only after the walk completes, so plaintext may have been written before tag failure, matching normal kernel AEAD behavior.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-asm.h`
- Purpose: Shared macro library for SM4 Crypto Extension assembly files. It abstracts round-key loading and 1/2/4/8-block encrypt primitives in both native and big-endian transformed forms.
- Important symbols: `SM4_PREPARE`, `SM4_CRYPT_BLK*`, `SM4_CRYPT_BLK*_BE`. Dependencies are implicit on `sm4e` instruction definitions in includers and on `v24`-`v31` holding the 32 round keys. Risks/study notes: macros clobber a fixed register set and embed endian shuffles (`rev32`, `rev64`, `ext`); callers must match that contract exactly.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-ccm-core.S`
- Purpose: SM4-CCM assembly backend implementing CBC-MAC update, final tag masking with `ctr0`, and combined encrypt/decrypt loops using ARMv8 SM4 instructions.
- Important symbols: `sm4_ce_cbcmac_update`, `sm4_ce_ccm_final`, `sm4_ce_ccm_enc`, `sm4_ce_ccm_dec`, plus `inc_le128`. It depends on `sm4-ce-asm.h` macros and manual `sm4e` opcode encoding. Risks/study notes: encryption and decryption tail-byte loops update MAC differently (`MAC ^= input` vs `MAC ^= output`), which is correct for CCM but easy to mistake; counter state is stored back only on block paths, not immediate tail-return paths.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-ccm-glue.c`
- Purpose: CCM AEAD glue for SM4-CE, responsible for key expansion, RFC/NIST CCM formatting, AAD CBC-MAC accumulation, streaming data walk, and final tag copy/compare.
- Important symbols/config: `ccm_setkey`, `ccm_setauthsize`, `ccm_format_input`, `ccm_calculate_auth_mac`, `ccm_crypt`, `sm4_ccm_alg`. Dependencies include `sm4-ce.h`, `scatterwalk`, `skcipher_walk`, and `scoped_ksimd()`. Risks/study notes: `ccm_setauthsize` only enforces even and `>=4` here; `ccm_format_input` truncates `L` to 4 because Linux message length is `u32`, so this implementation is intentionally bounded by kernel API size rather than full CCM theoretical range.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-cipher-core.S`
- Purpose: Minimal single-block SM4 Crypto Extension backend used by the standalone `sm4-ce` cipher driver. It encrypts/decrypts one block with a provided round-key schedule.
- Important symbols: `sm4_ce_do_crypt`, local `sm4e` macro, and fixed use of `v0`-`v8`. Dependencies are only `asm/assembler.h` and the caller-provided key schedule layout. Risks/study notes: endianness conversion is baked into the routine (`rev32`, `rev64`, `ext`); no batching or mode logic exists here.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-cipher-glue.c`
- Purpose: Registers the simple block cipher algorithm `sm4`/`sm4-ce` with Crypto Extensions acceleration and software fallback when SIMD is unavailable.
- Important symbols/config: `sm4_ce_setkey`, `sm4_ce_encrypt`, `sm4_ce_decrypt`, `sm4_ce_alg`, `module_cpu_feature_match(SM4, ...)`. It depends on generic `sm4_expandkey` and the assembly `sm4_ce_do_crypt`. Risks/study notes: fallback and accelerated paths use different implementations but share the same key schedule type, so behavioral equivalence depends on exact schedule format compatibility.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-core.S`
- Purpose: Main SM4 Crypto Extensions backend for key expansion, ECB/CBC/CTR/XTS, CBC-CTS, and MAC update. This is the central performance implementation used by multiple glue modules.
- Important symbols: `sm4_ce_expand_key`, `sm4_ce_crypt`, `sm4_ce_cbc_*`, `sm4_ce_ctr_enc`, `sm4_ce_xts_*`, `sm4_ce_mac_update`; helper macros `tweak_next`, `inc_le128`; rodata masks `.Lbswap128_mask` and `.Lcts_permute_table`. Risks/study notes: XTS and CTS use overlapping loads/stores and table-based byte selection for stolen blocks; MAC update has `enc_before`/`enc_after` flags that change whether the digest is encrypted around the block sequence, so callers must match the exact CMAC/XCBC/CBC-MAC protocol.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-gcm-core.S`
- Purpose: SM4-GCM fused assembly backend combining SM4-CTR and PMULL GHASH, plus GHASH table setup. It mirrors the AES GCM design but with SM4 encryption.
- Important symbols: `sm4_ce_pmull_ghash_setup`, `pmull_ghash_update`, `sm4_ce_pmull_gcm_enc`, `sm4_ce_pmull_gcm_dec`; macros `PMUL_128x128`, `REDUCTION`, `GTAG_HASH_LENGTHS`, `inc32_le128`. Dependencies are `sm4-ce-asm.h`, PMULL support, and precomputed H/H^2/H^3/H^4 tables. Risks/study notes: encrypt and decrypt use different batching widths (4x vs 3x) to balance registers; GHASH bit-order conversion uses `rbit`, so endian/bit reflection is fundamental to understanding correctness.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-gcm-glue.c`
- Purpose: Registers `gcm(sm4)` AEAD and drives the fused SM4+PMULL assembly. It handles key expansion, GHASH table setup, AAD hashing, request walking, IV formatting, and tag verification.
- Important symbols/config: `sm4_gcm_ctx`, `gcm_setkey`, `gcm_calculate_auth_mac`, `gcm_crypt`, `sm4_gcm_alg`. It depends on SM4 CE key expansion, PMULL GHASH assembly, `scatterwalk`, and requires PMULL at init while `module_cpu_feature_match(SM4, ...)` ensures SM4 instructions. Risks/study notes: init checks PMULL but module loading is also gated by SM4 CPU feature; as with AES-GCM, decrypt compares the tag after processing and may already have produced plaintext.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce-glue.c`
- Purpose: Broad SM4 Crypto Extensions glue registering skcipher modes (`ecb/cbc/ctr/cts-cbc/xts`) and shash MACs (`cmac/xcbc/cbcmac`), all backed by `sm4-ce-core.S`.
- Important symbols/config: exported low-level helpers, `sm4_xts_ctx`, `sm4_mac_tfm_ctx`, `sm4_mac_desc_ctx`, `sm4_setkey`, `sm4_xts_setkey`, `sm4_cbc_cts_crypt`, `sm4_xts_crypt`, MAC setkey/final paths, `sm4_algs[]`, `sm4_mac_algs[]`. Dependencies include `crypto/xts.h`, `scatterwalk`, `skcipher_walk`, and `scoped_ksimd()`. Risks/study notes: `sm4_mac_update` returns leftover byte count rather than buffering internally, so finalizers expect the caller/framework to pass only the tail block; `xcbc(sm4)` reuses `sm4_cmac_finup`, meaning protocol differences are encoded entirely by the precomputed constants.

## `sources/bpf-next/arch/arm64/crypto/sm4-ce.h`
- Purpose: Small shared header exposing only the SM4 CE helpers needed by other SM4 modules.
- Important symbols: prototypes for `sm4_ce_expand_key`, `sm4_ce_crypt_block`, `sm4_ce_cbc_enc`. Study note: this is intentionally narrow; most assembly entry points remain private to their owning glue files.

## `sources/bpf-next/arch/arm64/crypto/sm4-neon-core.S`
- Purpose: NEON-only SM4 backend that implements ECB, CBC decrypt, and CTR without the SM4 architectural extension, using table lookups against `crypto_sm4_sbox`.
- Important symbols: `SM4_PREPARE`, transpose/rotate macros, `ROUND4`/`ROUND8`, `sm4_neon_crypt`, `sm4_neon_cbc_dec`, `sm4_neon_ctr_crypt`. Dependencies are the S-box symbol and standard assembler helpers. Risks/study notes: register transposition is the core trick for parallel block processing; CBC encrypt is absent here and handled in C with scalar `sm4_crypt_block`, so mode coverage is intentionally asymmetric.

## `sources/bpf-next/arch/arm64/crypto/sm4-neon-glue.c`
- Purpose: Registers lower-priority NEON fallback skciphers for SM4 ECB/CBC/CTR.
- Important symbols/config: `sm4_setkey`, `sm4_ecb_do_crypt`, `sm4_cbc_encrypt` (scalar loop), `sm4_cbc_decrypt`, `sm4_ctr_crypt`, and `sm4_algs[]`. Dependencies include generic `sm4_expandkey`, SIMD wrappers, and the NEON assembly helpers. Risks/study notes: CBC encrypt is scalar while decrypt/CTR are vectorized, so performance characteristics differ by direction; unlike the CE driver, init has no explicit CPU feature check beyond ordinary module loading.

## `sources/bpf-next/arch/arm64/hyperv/Makefile`
- Purpose: Builds the arm64 Hyper-V support objects `hv_core.o` and `mshyperv.o`.
- Important configuration: `obj-y` means always built when this directory is selected. Study note: the split matches low-level hypercall helpers vs. platform initialization.

## `sources/bpf-next/arch/arm64/hyperv/hv_core.c`
- Purpose: Low-level ARM64 Hyper-V invocation layer: generic hypercalls, fast hypercalls, VP register access, and panic reporting.
- Important symbols: `hv_do_hypercall`, `hv_do_fast_hypercall8`, `hv_do_fast_hypercall16`, `hv_set_vpreg`, `hv_get_vpreg_128`, `hv_get_vpreg`, `hyperv_report_panic`. Dependencies include SMCCC HVC interfaces, `virt_to_phys`, Hyper-V register constants, and `BUG_ON`. Risks/study notes: `hv_set_vpreg`/`hv_get_vpreg_128` treat failures as fatal hypervisor breakage; `hyperv_report_panic` uses a static non-atomic guard and relies on higher-level panic serialization.

## `sources/bpf-next/arch/arm64/hyperv/mshyperv.c`
- Purpose: Hyper-V environment detection and early init for arm64 guests, including guest ID setup, feature discovery, common init, and CPU hotplug hookup.
- Important symbols/config: `hyperv_detect_via_acpi`, `hyperv_detect_via_smccc`, `hyperv_init` as `early_initcall`, `hv_get_hypervisor_version`, `hv_is_hyperv_initialized`, `hyperv_initialized`. Dependencies include ACPI FADT hypervisor ID, SMCCC UUID probing, and shared Hyper-V common code (`hv_common_init`, `ms_hyperv_*`). Risks/study notes: detection is deliberately non-fatal and returns success in non-Hyper-V environments; feature fields are read from VP registers and copied into global `ms_hyperv`, so ordering and one-time init matter.

## `sources/bpf-next/arch/arm64/include/asm/Kbuild`
- Purpose: Declares generated/exported asm headers for arm64 kbuild.
- Important configuration: `syscall-y` lists syscall table headers; `generic-y` reuses generic headers; `generated-y` marks generated CPU/sysreg capability headers. Study note: this file shapes what lands in `usr/include`-style exports and generated dependency flow.

## `sources/bpf-next/arch/arm64/include/asm/acenv.h`
- Purpose: Minimal arm64 ACPICA environment header required by ACPI core.
- Important configuration: only include guards and a note that ACPI core requires it unconditionally. Study note: this is a stub placeholder, not a policy header.

## `sources/bpf-next/arch/arm64/include/asm/acpi.h`
- Purpose: Main arm64 ACPI interface header covering MADT validation, ACPI enable/disable plumbing, CPU mapping helpers, parking protocol hooks, APEI, and NUMA helpers.
- Important symbols/config: `BAD_MADT_GICC_ENTRY`, `arch_get_idle_state_flags`, `disable_acpi`, `enable_acpi`, `acpi_has_cpu_in_madt`, `acpi_get_enable_method`, plus many `#ifdef CONFIG_*` gated declarations. Dependencies include ACPI, PSCI, memblock, ptrace, and SMP platform headers. Risks/study notes: behavior varies sharply with config; many helpers collapse to stubs, so call sites must tolerate `-ENOSYS`/`false` in non-ACPI builds.

## `sources/bpf-next/arch/arm64/include/asm/alternative-macros.h`
- Purpose: Defines the arm64 alternatives patching DSL for both C inline asm and pure assembly, including callback-based alternatives.
- Important symbols/config: `ALTINSTR_ENTRY`, `ALTERNATIVE`, `ALTERNATIVE_CB`, `alternative_if/_else/_endif`, `ARM64_CB_SHIFT`, and C helpers `alternative_has_cap_likely/unlikely`. Dependencies include cpucap numbering, instruction-size assumptions, and `.altinstructions` section layout. Risks/study notes: replacement instruction lengths must match original lengths exactly; callback cpucaps are overloaded with `ARM64_CB_BIT`, so cap-space limits are enforced at compile time.

## `sources/bpf-next/arch/arm64/include/asm/alternative.h`
- Purpose: Public arm64 alternatives API for C code and assembly consumers.
- Important symbols: `struct alt_instr`, `alternative_cb_t`, `apply_boot_alternatives`, `apply_alternatives_all`, `alternative_is_applied`, module patch helpers, `alt_cb_patch_nops`. Study note: this header is intentionally thin; most mechanics live in `alternative-macros.h` and runtime patching code elsewhere.

## `sources/bpf-next/arch/arm64/include/asm/apple_m1_pmu.h`
- Purpose: Register definitions and bitfields for Apple M1 implementation-defined PMU counters and controls.
- Important symbols: `SYS_IMP_APL_PMC*`, `SYS_IMP_APL_PMCR*`, `SYS_IMP_APL_PMESR*`, `SYS_IMP_APL_PMSR_EL1`, and associated enable/filter/overflow masks. Dependencies include `sys_reg()` encoding and generic bit macros. Study note: this is purely a hardware contract header; semantics rely on Apple PMU driver code elsewhere.

## `sources/bpf-next/arch/arm64/include/asm/arch_gicv3.h`
- Purpose: Low-level arm64 GICv3 system-register accessors and architectural quirks handling.
- Important symbols/config: `gic_read_iar_common`, `gic_read_iar_cavium_thunderx`, `gic_write_dir`, `gic_write_sre`, `gic_prio_masking_enabled`, `gic_has_relaxed_pmr_sync`. Dependencies include alternatives/cpucaps, barrier helpers, and `SYS_ICC_*` sysregs. Risks/study notes: `gic_read_iar()` can patch in the ThunderX workaround, so interrupt acknowledge behavior is capability-dependent; PMR masking sync semantics are also feature-gated.

## `sources/bpf-next/arch/arm64/include/asm/arch_timer.h`
- Purpose: arm64 architectural timer accessor header with erratum indirection and ECV-aware counter reads.
- Important symbols/config: `arch_timer_erratum_workaround`, `erratum_handler()`, `arch_timer_read_cntpct_el0`, `arch_timer_read_cntvct_el0`, `arch_timer_reg_write_cp15`, `__arch_counter_get_cntp/vct*`, event-stream helpers. Dependencies include alternatives, per-CPU workaround pointers, and generic clocksource interfaces. Risks/study notes: stable vs. direct reads differ when erratum handlers are installed; ECV support patches out `isb`+legacy counter reads in favor of self-synchronized system registers.

## `sources/bpf-next/arch/arm64/include/asm/archrandom.h`
- Purpose: arm64 hardware/randomness helper layer covering SMCCC TRNG probing plus RNDR/RNDRRS access.
- Important symbols/config: `smccc_probe_trng`, `__arm64_rndr`, `__arm64_rndrrs`, `__cpu_has_rng`, `arch_get_random_longs`, `arch_get_random_seed_longs`, `__early_cpu_has_rndr`. Dependencies include SMCCC, cpufeatures, and system capability finalization state. Risks/study notes: seed API prefers SMCCC TRNG semantics over RNDRRS; pre-finalization capability checks avoid cross-CPU scheduling issues by using `this_cpu_has_cap` in non-preemptible early contexts.

## `sources/bpf-next/arch/arm64/include/asm/arm-cci.h`
- Purpose: tiny platform hook header for CCI secure-access capability.
- Important symbol: `platform_has_secure_cci_access()` always returns `false`. Study note: this is effectively an arm64 default stub.

## `sources/bpf-next/arch/arm64/include/asm/arm_dsu_pmu.h`
- Purpose: Low-level sysreg definitions and helpers for the Arm DynamIQ Shared Unit PMU.
- Important symbols: `CLUSTERPM*` sysreg encodings and helpers like `__dsu_pmu_read_pmcr`, `__dsu_pmu_select_counter`, `__dsu_pmu_set_event`, counter enable/interrupt helpers. Dependencies include `read_sysreg_s`/`write_sysreg_s` and build-bug macros. Risks/study notes: selection is stateful via `CLUSTERPMSELR_EL1`, so callers must assume helper ordering; invalid `pmceid` index intentionally triggers `BUILD_BUG()`.

## `sources/bpf-next/arch/arm64/include/asm/arm_pmuv3.h`
- Purpose: Inline accessors for architectural PMUv3 registers and feature queries.
- Important symbols/config: `read_pmevcntrn`, `write_pmevcntrn`, `write_pmevtypern`, `read_pmuver`, `pmuv3_has_icntr`, `write_pmcr`, `read_pmccntr`, `read_pmceid*`, and version predicates `is_pmuv3p4/p5/p9`. Dependencies include `PMEVN_SWITCH`, cpufeatures, sysreg access, and KVM host headers. Study note: all event-counter indexed access relies on the macro switch expansion, so supported counter count is compile-time encoded elsewhere.

## `sources/bpf-next/arch/arm64/include/asm/asm-bug.h`
- Purpose: Assembly-side BUG/WARN support, including optional verbose bug table entries.
- Important symbols/config: `ASM_BUG_FLAGS`, `ASM_BUG`, `ARCH_WARN_ASM`, and internal `__BUG_ENTRY*` macros. Dependencies include `BUG_BRK_IMM` and `CONFIG_GENERIC_BUG`/`CONFIG_DEBUG_BUGVERBOSE`. Risks/study notes: emitted metadata format changes with config, so assembly callers should treat these macros as opaque ABI generators rather than manually reproducing sections.

## `sources/bpf-next/arch/arm64/include/asm/asm-extable.h`
- Purpose: Assembly/C macros for populating arm64 exception tables with typed fixup metadata.
- Important symbols/config: exception types `EX_TYPE_*`, `EX_DATA_*` field encodings, `__ASM_EXTABLE_RAW`, `_ASM_EXTABLE_UACCESS*`, `_ASM_EXTABLE_LOAD_UNALIGNED_ZEROPAD`, and assembler helper macros. Dependencies include GPR-number encoding support and `__ex_table` section format. Study note: arm64 extable entries carry richer typed data than plain `(fault,fixup)` pairs, which downstream fault handlers interpret.

## `sources/bpf-next/arch/arm64/include/asm/asm-offsets.h`
- Purpose: simple indirection to generated assembly offsets.
- Important dependency: includes `<generated/asm-offsets.h>`. Study note: this is a stable include point for assembly sources that should not know the generated path directly.

## `sources/bpf-next/arch/arm64/include/asm/asm-prototypes.h`
- Purpose: provides C-visible prototypes for exported assembly symbols so modversion CRC generation works.
- Important symbols: includes common asm prototype headers plus explicit declarations for `__ashlti3`, `__ashrti3`, `__lshrti3`, and `__hwasan_tag_mismatch`. Study note: the HWASAN prototype is intentionally approximate because the real calling convention is custom.

## `sources/bpf-next/arch/arm64/include/asm/asm-uaccess.h`
- Purpose: assembly macros for enabling/disabling user access and generating fault-tolerant unprivileged loads/stores.
- Important symbols/config: `uaccess_ttbr0_disable/enable`, `USER`, `USER_CPY`, `user_ldp`, `user_stp`, `user_ldst`; PAN handling is conditional on `CONFIG_ARM64_SW_TTBR0_PAN` and `ARM64_HAS_PAN`. Dependencies include alternatives, extable helpers, MMU constants, and task/thread offsets. Risks/study notes: software PAN path disables IRQs around TTBR updates to avoid preemption hazards; generated uaccess sequences rely on paired extable entries because LDTR/STTR lack post-increment forms.

## `sources/bpf-next/arch/arm64/include/asm/asm_pointer_auth.h`
- Purpose: assembly helpers for installing kernel/user pointer-authentication keys and enabling PAuth controls.
- Important symbols/config: `ptrauth_keys_install_kernel*`, `ptrauth_keys_install_user`, `ptrauth_keys_init_cpu`, with heavy `CONFIG_ARM64_PTR_AUTH*` and `ARM64_HAS_ADDRESS_AUTH` gating. Dependencies include thread key layout offsets and sysreg definitions for APIA key registers. Risks/study notes: macros are mostly no-ops when configs/features are absent; CPU init path manually inspects ISA feature fields before setting `SCTLR_EL1` enable bits.

## `sources/bpf-next/arch/arm64/include/asm/assembler.h`
- Purpose: central arm64 assembly support header providing aliases, barriers, addressing helpers, cache/TLB macros, frame macros, alternatives wrappers, MMU helpers, and many common routines.
- Important symbols/config: `CPU_BE/CPU_LE`, `adr_l`/`ldr_l`, per-CPU accessors, cache maintenance macros, `frame_push/pop`, `phys_to_ttbr`, `set_sctlr*`, BTI/property-note emitters, Spectre-BHB mitigation helpers. Dependencies are broad: alternatives, bug/extable support, cpufeatures, page tables, thread info, debug monitors. Risks/study notes: many macros encode subtle ABI contracts (frame layout, clobbers, section emission, alternative lengths); this is foundational infrastructure, so downstream assembly must use it consistently rather than duplicating logic.

## `sources/bpf-next/arch/arm64/include/asm/atomic.h`
- Purpose: top-level arm64 atomic API definitions mapping generic atomic operations onto LSE-or-LL/SC backends.
- Important symbols: generated `arch_atomic*` and `arch_atomic64*` ops/fetch-return variants, `arch_atomic64_dec_if_positive`, and read/set macros. Dependencies include `asm/lse.h`, `asm/cmpxchg.h`, and barriers. Study note: actual implementation choice is hidden behind `__lse_ll_sc_body`, so this header is the public inline façade.

## `sources/bpf-next/arch/arm64/include/asm/atomic_ll_sc.h`
- Purpose: fallback LL/SC implementation of arm64 atomic ops and cmpxchg, used when LSE is unavailable or not selected.
- Important symbols: macro families `ATOMIC_OP`, `ATOMIC_FETCH_OP`, `ATOMIC64_*`, `__ll_sc_atomic64_dec_if_positive`, `__ll_sc__cmpxchg_case_*`, `__ll_sc__cmpxchg128*`. Dependencies include inline asm constraints, acquire/release/dmb variants, and `u128` helpers. Risks/study notes: correctness depends on exclusive-load/store retry loops and exact memory-order suffix placement; comments note constraint quirks and assembler alias issues (`bic` immediate), which are important when modifying these macros.
