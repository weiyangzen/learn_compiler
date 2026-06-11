## `sources/bpf-next/include/asm-generic/uaccess.h`
Purpose: generic kernel/user copy and scalar access helpers for architectures sharing address space with userspace, especially NOMMU-style setups. Key symbols/config: `CONFIG_UACCESS_MEMCPY` switches scalar fast paths to inline unaligned loads/stores via `__get_user_fn()` / `__put_user_fn()`, while `get_user`, `put_user`, `clear_user`, `raw_copy_{from,to}_user`, and nofault macros define the public contract; `access_ok()`, `might_fault()`, and `__chk_user_ptr()` gate usage. Dependencies/integration: relies on `linux/string.h`, `asm-generic/access_ok.h`, unaligned helpers, and external `__get_user_bad()`, `__put_user_bad()`, `strncpy_from_user()`, `strnlen_user()`. Risks/study notes: these implementations assume plain memory access is valid once `access_ok()` passes, so they are much less fault-tolerant than arch-specific MMU-aware versions; scalar helpers hard-require compile-time sizes 1/2/4/8 and use force-casts heavily.

## `sources/bpf-next/include/asm-generic/unwind_user.h`
Purpose: placeholder generic user-unwinding header. Key symbols/config: only include guards, no API. Dependencies/integration: gives architectures a common path to include even when no generic user unwind interface exists. Risks/study notes: absence of declarations means all real behavior must come from arch-specific overrides.

## `sources/bpf-next/include/asm-generic/user.h`
Purpose: placeholder for legacy `struct user` definitions used by old a.out support. Key symbols/config: only include guards and comment explaining modern architectures generally do not use it. Dependencies/integration: keeps include paths stable for generic code expecting `<asm/user.h>`. Risks/study notes: no ABI is defined here; consumers must not assume `struct user` exists.

## `sources/bpf-next/include/asm-generic/vdso/vsyscall.h`
Purpose: generic vDSO helper defaults for time and RNG shared data and per-arch update hooks. Key symbols/config: weak-default inline hooks `__arch_get_vdso_u_time_data()`, `__arch_get_vdso_u_rng_data()`, `__arch_update_vdso_clock()`, `__arch_sync_vdso_time_data()`, all suppressible by predefining the macro names. Dependencies/integration: expects global `vdso_u_time_data`, `vdso_u_rng_data`, and vDSO structs to exist elsewhere; excluded from assembly. Risks/study notes: defaults are intentionally no-op, so architectures that need synchronization or alternate storage must override them.

## `sources/bpf-next/include/asm-generic/vermagic.h`
Purpose: generic module version-magic arch suffix definition. Key symbols/config: `MODULE_ARCH_VERMAGIC` defaults to empty string. Dependencies/integration: consumed by module build/versioning logic when an architecture has no special vermagic fragment. Risks/study notes: if an architecture needs ABI-distinguishing text and forgets to override this, modules may look more compatible than they are.

## `sources/bpf-next/include/asm-generic/vga.h`
Purpose: placeholder generic VGA header. Key symbols/config: include guards only. Dependencies/integration: provides a stable `<asm/vga.h>` include target for architectures without special VGA support. Risks/study notes: no functionality here.

## `sources/bpf-next/include/asm-generic/video.h`
Purpose: generic framebuffer/video MMIO helpers and default framebuffer page-protection policy. Key symbols/config: `pgprot_framebuffer()` defaults to `pgprot_writecombine()`, `video_is_primary_device()` defaults false, and `fb_read*`/`fb_write*`/`fb_memcpy_*io`/`fb_memset` wrap raw or relaxed I/O accessors. Dependencies/integration: pulls in MM/page-table and I/O headers, and is intended to be included from arch `<asm/fb.h>`. Risks/study notes: helpers intentionally avoid endian swapping and strict ordering, which is right for framebuffer memory but unsafe for register-style MMIO; arch overrides can replace any helper by predefining its name.

## `sources/bpf-next/include/asm-generic/vmlinux.lds.h`
Purpose: the generic macro library for building architecture linker scripts, defining section layout, symbol boundaries, feature-gated data tables, discard rules, debug sections, and per-CPU placement. Key symbols/config: major macros include `TEXT_MAIN`, `RO_DATA()`, `RW_DATA()`, `INIT_*`, `BSS_SECTION()`, `PERCPU_SECTION()`, `NOTES`, `BTF`, `ORC_UNWIND_TABLE`, `MCOUNT_REC`, many config-driven tables (`OF_TABLE`, `LSM_TABLE`, `KUNIT_*`, etc.), and discard policy via `DISCARDS`; `LOAD_OFFSET`, `RO_EXCEPTION_TABLE_ALIGN`, `EMITS_PT_NOTE`, and many `CONFIG_*` options reshape layout. Dependencies/integration: this is consumed directly by arch linker scripts and by subsystems that place objects into custom ELF sections expected here. Risks/study notes: section order and alignment are correctness-critical; comments document ambiguity with `-ffunction-sections` naming like `.text.startup`, and many symbol ranges (`__start_*`, `__stop_*`) form ABI contracts for runtime scanners.

## `sources/bpf-next/include/asm-generic/word-at-a-time.h`
Purpose: architecture-generic word-parallel zero-byte detection primitives used by string/memory scanning code. Key symbols/config: endian-specific `struct word_at_a_time`, `WORD_AT_A_TIME_CONSTANTS`, `has_zero()`, `prep_zero_mask()`, `create_zero_mask()`, `find_zero()`, and little-endian byte-count helpers. Dependencies/integration: relies on bitops, word splitting, and byte order; callers typically use this for optimized `strlen`/`strnlen`-style loops. Risks/study notes: behavior differs materially between big- and little-endian paths, especially mask formats; callers must use the whole helper protocol, not mix masks across paths.

## `sources/bpf-next/include/clocksource/arm_arch_timer.h`
Purpose: shared declarations and register bit definitions for the ARM architectural timer/clocksource stack. Key symbols/config: control bits (`ARCH_TIMER_CTRL_*`, `CNTHCTL_*`), PPI/SPI enums, event-stream constants, `arch_timer_kvm_info`, `arch_timer_mem_frame`, `arch_timer_mem`, and config-gated APIs such as `arch_timer_get_rate()` and `arch_timer_read_counter`. Dependencies/integration: used by ARM/arm64 timer drivers, KVM time virtualization, and memory-mapped frame handling. Risks/study notes: the non-`CONFIG_ARM_ARCH_TIMER` stubs silently return zeros/false, so code using them must tolerate absent hardware support.

## `sources/bpf-next/include/clocksource/hyperv_timer.h`
Purpose: Hyper-V guest timer/clocksource interface, including the TSC page read protocol. Key symbols/config: timer limits, setup/cleanup externs under `CONFIG_HYPERV_TIMER`, and inline `hv_read_tsc_page_tsc()` implementing the sequence-checked `tsc_scale`/`tsc_offset` read with `smp_rmb()`. Dependencies/integration: depends on `hyperv/hvhdk.h`, arch `hv_get_raw_timer()`, and Hyper-V TSC page layout. Risks/study notes: a `tsc_sequence` of `0` is treated as unreliable time source; the double-sequence read protocol is mandatory to avoid torn updates.

## `sources/bpf-next/include/clocksource/pxa.h`
Purpose: minimal init hook for the PXA timer driver. Key symbols/config: `pxa_timer_nodt_init(int irq, void __iomem *base)`. Dependencies/integration: lets board or platform code initialize the timer without device tree mediation. Risks/study notes: no register definitions are exposed here, so this header is purely an entry point.

## `sources/bpf-next/include/clocksource/samsung_pwm.h`
Purpose: shared interface between Samsung PWM clocksource code and PWM driver code. Key symbols/config: `SAMSUNG_PWM_NUM`, config-gated shared `samsung_pwm_lock`, `samsung_pwm_variant`, and `samsung_pwm_clocksource_init()`. Dependencies/integration: ties clocksource init to the PWM hardware block, with variant flags describing register/model differences. Risks/study notes: the lock’s visibility depends on `CONFIG_CLKSRC_SAMSUNG_PWM`, matching the comment about static-vs-shared ownership.

## `sources/bpf-next/include/clocksource/timer-davinci.h`
Purpose: configuration contract for the TI DaVinci timer/clocksource driver. Key symbols/config: IRQ index enum, `davinci_timer_cfg` describing register/IRQ resources and optional compare-register mode, plus `davinci_timer_register()`. Dependencies/integration: used during platform registration with a `struct clk` and resource descriptions. Risks/study notes: the comment highlights a special split-timer mode where the bottom half is reused for both roles and IRQ wiring must match the chosen compare register.

## `sources/bpf-next/include/clocksource/timer-goldfish.h`
Purpose: register map and init prototype for the Goldfish virtual timer clocksource. Key symbols/config: offsets for time/alarm/IRQ control registers and `goldfish_timer_init()`. Dependencies/integration: intended for emulator/virtual-platform timer drivers using an MMIO base plus IRQ. Risks/study notes: timer reads are split into low/high semantics, and the comments document the ordering assumption.

## `sources/bpf-next/include/clocksource/timer-riscv.h`
Purpose: exposes RISC-V clocksource multiplier/shift computation. Key symbols/config: `riscv_cs_get_mult_shift(u32 *mult, u32 *shift)`. Dependencies/integration: small cross-file API for converting the RISC-V timer frequency into kernel clocksource scaling factors. Risks/study notes: no fallback or range guidance is present here; callers depend on implementation correctness elsewhere.

## `sources/bpf-next/include/clocksource/timer-ti-dm.h`
Purpose: shared register definitions and basic types for OMAP dual-mode timers. Key symbols/config: source selectors, interrupt bits, trigger types, hardware capability flags, empty `struct omap_dm_timer`, `omap_dm_timer_modify_idlect_mask()`, and a large set of v1/v2 register offsets and control/write-pending bits. Dependencies/integration: feeds timer driver code and SoC support code that need exact register layout knowledge across IP versions. Risks/study notes: comments explicitly separate `iobase` vs `func_base` layouts for v1/v2; consumers must respect posted-write pending bits to avoid lost register updates.

## `sources/bpf-next/include/clocksource/timer-xilinx.h`
Purpose: shared register definitions and helper APIs for Xilinx AXI timer drivers. Key symbols/config: TCSR/TLR/TCR offsets, `TCSR_*` control bits, `xilinx_timer_priv`, and helpers `xilinx_timer_tlr_cycles()` / `xilinx_timer_get_period()`. Dependencies/integration: sits between regmap/clock-backed timer implementations and hardware-specific period/load calculations. Risks/study notes: the TLR helper assumes callers already validated that `cycles` fits the hardware counter width.

## `sources/bpf-next/include/crypto/acompress.h`
Purpose: public async compression/decompression API, including request layout, allocation helpers, and source/destination mode flags. Key symbols/config: `struct acomp_req`, `struct crypto_acomp`, request flags for SG vs virtual and DMA vs non-DMA, stack/clone macros, request alloc/free helpers, parameter setters including folio-backed convenience wrappers, and `crypto_acomp_{compress,decompress}()`. Dependencies/integration: builds on the generic async crypto request model, scatterlists, folios, and core crypto transform allocation. Risks/study notes: private flags are preserved through callback setup, request ownership can be on-stack or heap, and algorithms must interpret the SG/virt/NONDMA combinations correctly.

## `sources/bpf-next/include/crypto/aead.h`
Purpose: public AEAD transform/request API for authenticated encryption with associated data. Key symbols/config: `struct aead_request`, `struct aead_alg`, `struct crypto_aead`, sync wrapper `crypto_sync_aead`, key/authsize setters, request allocation and stack macros, and request setters for callback, crypt buffers, and associated-data length. Dependencies/integration: anchored in the generic crypto transform API and scatterlist-based I/O; comments define the source/destination layout contract and special IPsec IV duplication quirks. Risks/study notes: callers must size destination buffers for ciphertext plus tag on encrypt and handle `-EBADMSG` on decrypt; associated data is logically present in output layout even when not written out-of-place.

## `sources/bpf-next/include/crypto/aes-cbc-macs.h`
Purpose: prepared-key and streaming-context interfaces for AES-CMAC, AES-XCBC-MAC, and the internal AES-CBC-MAC helper used by CCM. Key symbols/config: `aes_cmac_key`, `aes_cmac_ctx`, one-shot and incremental CMAC APIs, `aes_xcbcmac_preparekey()`, and `aes_cbcmac_ctx` plus CBC-MAC update/final helpers. Dependencies/integration: depends on `crypto/aes.h` prepared AES encryption keys. Risks/study notes: CMAC/XCBC share update/final logic but differ in key preparation; comments explicitly warn that CBC-MAC is unsafe for variable-length messages and should only back AES-CCM.

## `sources/bpf-next/include/crypto/aes.h`
Purpose: common AES constants, prepared-key structures, arch-specific key storage formats, generic key expansion APIs, and block/mode helper declarations. Key symbols/config: key/block-size macros, `aes_enckey` vs `aes_key`, `crypto_aes_ctx`, `aes_check_keylen()`, `aes_{preparekey,prepareenckey,encrypt,decrypt}()`, and many arch-specific assembly entry points gated by `CONFIG_*`. Dependencies/integration: core building block for many symmetric modes and higher-level constructions; architecture-specific unions allow backend implementations to replace the default round-key representation. Risks/study notes: callers are responsible for zeroizing raw/prepared keys after use, and decryption support requires `struct aes_key` rather than `struct aes_enckey`; the transparent-union `aes_encrypt_arg` is a notable API convenience.

## `sources/bpf-next/include/crypto/akcipher.h`
Purpose: public-key encryption/decryption transform and request API. Key symbols/config: `struct akcipher_request`, `struct crypto_akcipher`, `struct akcipher_alg`, request alloc/free/callback/set_crypt helpers, max-size query, sync helper prototypes, and public/private key setters. Dependencies/integration: layered on the generic async crypto API with scatterlist I/O. Risks/study notes: `dst_len` is both input capacity and output/result-size channel, including on error for insufficient space; callers must set keys before `crypto_akcipher_maxsize()`.

## `sources/bpf-next/include/crypto/algapi.h`
Purpose: low-level crypto algorithm registration/template/spawn/queue infrastructure used by algorithm implementations, not end users. Key symbols/config: registration functions for algs/templates/instances, `crypto_instance`, `crypto_template`, `crypto_spawn`, `crypto_queue`, attribute helpers, DMA/context alignment helpers, inherited-flag logic, notification API, and backlog helpers. Dependencies/integration: central glue for composed algorithms, module autoloading (`MODULE_ALIAS_CRYPTO`), and async request queueing. Risks/study notes: instance/spawn lifecycle has pre- vs post-registration states encoded in unions/flags, and alignment helpers distinguish ordinary tfm context alignment from DMA-safe alignment.

## `sources/bpf-next/include/crypto/arc4.h`
Purpose: ARC4 key schedule and stream generation interface. Key symbols/config: key/block-size macros, `struct arc4_ctx`, `arc4_setkey()`, and `arc4_crypt()`. Dependencies/integration: standalone symmetric stream-cipher primitive. Risks/study notes: ARC4 is legacy/weak cryptography even though this header does not say so; block size `1` reflects stream semantics.

## `sources/bpf-next/include/crypto/aria.h`
Purpose: ARIA block cipher context, tables, and core round/key helper declarations. Key symbols/config: key/block-size macros, `aria_ctx`, large static S-box/transform tables (`s1`, `s2`, `x1`, `x2`), inline diffusion/key-add helpers, `aria_gsrk()`, and top-level `aria_encrypt()`, `aria_decrypt()`, `aria_set_key()`. Dependencies/integration: includes `crypto/algapi.h`, module/init headers, byte order, and errno; the header exposes much of the algorithm’s constant data and round structure directly. Risks/study notes: because the tables are `static const` in the header, each translation unit including it gets its own copies; the inline helpers make the round function readable for study but also couple code generation to include sites.

## `sources/bpf-next/include/crypto/authenc.h`
Purpose: helpers for parsing combined authentication+encryption keys for the `authenc`/Kerberos-style wrappers. Key symbols/config: attribute IDs, `crypto_authenc_key_param`, `crypto_authenc_keys`, and extraction helpers `crypto_authenc_extractkeys()` / `crypto_krb5enc_extractkeys()`. Dependencies/integration: used by composite AEAD-style wrappers that pack auth and enc subkeys into one encoded blob. Risks/study notes: the API is parse-only; all format/length validation burden sits in the extraction routines.

## `sources/bpf-next/include/crypto/b128ops.h`
Purpose: minimal 128-bit big-endian/little-endian block types and XOR helpers. Key symbols/config: `be128`, `le128`, `be128_xor()`, `le128_xor()`. Dependencies/integration: common utility layer for GCM/XTS/GF(2^128) code and other block-mode math. Risks/study notes: the structs encode ordering conventions in field layout, so mixing `be128` and `le128` without conversion is a correctness bug.

## `sources/bpf-next/include/crypto/blake2b.h`
Purpose: BLAKE2b hashing context definition plus init/one-shot convenience API. Key symbols/config: size enums, `blake2b_ctx`, IV constants, internal `__blake2b_init()`, public `blake2b_init`, `blake2b_init_key`, `blake2b_update`, `blake2b_final`, and one-shot `blake2b()`. Dependencies/integration: depends on basic types/string ops and uses `WARN_ON()` in debug builds for API misuse. Risks/study notes: keyed mode preloads the first full block buffer per BLAKE2 design; `outlen` and `keylen` validation is debug-only in the inline wrappers, not a hard runtime error path here.

## `sources/bpf-next/include/crypto/blake2s.h`
Purpose: BLAKE2s analogue of `blake2b.h` for 32-bit word state and smaller output/key sizes. Key symbols/config: size enums, `blake2s_ctx`, IV constants, shared-style init/update/final APIs, and one-shot `blake2s()`. Dependencies/integration: same API shape as BLAKE2b, enabling interchangeable higher-level use. Risks/study notes: same keyed-buffer preload behavior and same debug-only misuse checks; callers must choose appropriate output length up to 32 bytes.

## `sources/bpf-next/include/crypto/blowfish.h`
Purpose: Blowfish key schedule context and setkey prototype. Key symbols/config: key/block-size constants, `bf_ctx`, and `blowfish_setkey()`. Dependencies/integration: intended for block-cipher transform implementations built on the generic crypto API. Risks/study notes: this header exposes only key expansion, not encrypt/decrypt entry points, so consumers likely interact through transform ops elsewhere.

## `sources/bpf-next/include/crypto/cast5.h`
Purpose: CAST5 cipher context and core entry points. Key symbols/config: size macros, `cast5_ctx` with mask/rotation subkeys and `rr` round-count flag, `cast5_setkey()`, and low-level `__cast5_encrypt()` / `__cast5_decrypt()`. Dependencies/integration: depends on generic crypto types and shared CAST S-box tables via `cast_common.h`. Risks/study notes: `rr` encodes the RFC 2144 12-vs-16-round distinction from key size, so key setup is security-critical.

## `sources/bpf-next/include/crypto/cast6.h`
Purpose: CAST6 cipher context and entry points. Key symbols/config: size macros, `cast6_ctx`, internal `__cast6_setkey()`, wrapper `cast6_setkey()`, and low-level encrypt/decrypt functions. Dependencies/integration: also uses shared CAST constants from `cast_common.h`. Risks/study notes: both raw-context and `crypto_tfm`-based setkey APIs are exposed, which is useful for library reuse but easy to misuse inconsistently.

## `sources/bpf-next/include/crypto/cast_common.h`
Purpose: declarations for shared CAST S-box tables. Key symbols/config: `cast_s1` through `cast_s4`. Dependencies/integration: consumed by CAST5/CAST6 implementations. Risks/study notes: no sizes are restated here; callers assume 256-entry `u32` tables.

## `sources/bpf-next/include/crypto/chacha.h`
Purpose: common constants and helper APIs for ChaCha/XChaCha stream ciphers and HChaCha derivation. Key symbols/config: IV/key/block sizes, `chacha_state`, `chacha_block_generic()`, `hchacha_block{,_generic}()`, init helpers, `chacha_crypt()`, `chacha20_crypt()`, and `chacha_zeroize_state()`. Dependencies/integration: uses unaligned little-endian loads and supports multiple round counts. Risks/study notes: IV layout differs between ChaCha (`counter || nonce`) and XChaCha comments, and state zeroization is explicit rather than automatic.

## `sources/bpf-next/include/crypto/chacha20poly1305.h`
Purpose: one-shot and scatterlist-in-place ChaCha20-Poly1305/XChaCha20-Poly1305 AEAD helper API. Key symbols/config: nonce/key/tag sizes and encrypt/decrypt prototypes for raw buffers and SG in-place operations. Dependencies/integration: depends on scatterlists and is a higher-level construction over ChaCha20 and Poly1305. Risks/study notes: decrypt helpers return `bool` rather than errno, so failure is authentication failure only at this level; buffer lengths include ciphertext plus tag conventions that callers must know from implementation docs elsewhere.

## `sources/bpf-next/include/crypto/cryptd.h`
Purpose: interface to `cryptd`, the software async crypto daemon wrapper for AEAD algorithms. Key symbols/config: `struct cryptd_aead`, alloc/free helpers, child transform access, and `cryptd_aead_queued()`. Dependencies/integration: wraps synchronous or non-queued implementations into per-CPU queued async execution. Risks/study notes: `cryptd_aead_queued()` must be called without CPU migration, indicating per-CPU queue state assumptions.

## `sources/bpf-next/include/crypto/ctr.h`
Purpose: RFC3686 CTR-mode size constants. Key symbols/config: nonce/IV/block sizes for the RFC3686 AES-CTR profile. Dependencies/integration: tiny shared constant header for CTR implementations and protocol glue. Risks/study notes: only RFC3686-specific sizes are here, not generic CTR behavior.

## `sources/bpf-next/include/crypto/curve25519.h`
Purpose: Curve25519 scalar multiplication interface plus secret generation/clamping helpers. Key symbols/config: `CURVE25519_KEY_SIZE`, `curve25519_generic()`, checked wrappers `curve25519()` and `curve25519_generate_public()`, `curve25519_clamp_secret()`, and `curve25519_generate_secret()`. Dependencies/integration: depends on kernel RNG for secret generation. Risks/study notes: clamping is explicit and mandatory for private scalars; high-level helpers return `bool`, so callers must handle invalid/all-zero output conditions defined by implementations elsewhere.

## `sources/bpf-next/include/crypto/des.h`
Purpose: DES and 3DES context definitions, block operations, and key expansion APIs. Key symbols/config: key/block sizes, expanded-key sizes, `des_ctx`, `des3_ede_ctx`, block encrypt/decrypt functions, and key expansion helpers returning `-EINVAL`/`-ENOKEY`. Dependencies/integration: standalone primitive layer for DES-family modes. Risks/study notes: comments distinguish weak-key rejection from invalid-key rejection, with FIPS mode tightening 3DES behavior.

## `sources/bpf-next/include/crypto/df_sp80090a.h`
Purpose: derivation-function helper API for CTR-DRBG per SP800-90A. Key symbols/config: `crypto_drbg_ctr_df_datalen()` sizing helper and `crypto_drbg_ctr_df()` taking an AES encryption key, output workspace, seed list, and state/block lengths. Dependencies/integration: used by DRBG internals, not general callers; depends on AES prepared encryption keys and internal cipher helpers. Risks/study notes: sizing is caller-managed, so `crypto_drbg_ctr_df_datalen()` is part of the safety contract.

## `sources/bpf-next/include/crypto/dh.h`
Purpose: helper struct and encode/decode routines for passing Diffie-Hellman secrets through the KPP API. Key symbols/config: `struct dh` with private key and domain parameters, plus `crypto_dh_{key_len,encode_key,decode_key}` and unchecked `__crypto_dh_decode_key()`. Dependencies/integration: bridges structured DH parameters to the packed secret blob expected by `crypto_kpp_set_secret()`. Risks/study notes: decode points into the original buffer rather than copying, so lifetime/immutability of `buf` matters.

## `sources/bpf-next/include/crypto/drbg.h`
Purpose: internal SP800-90A DRBG state, capability flags, and helper wrappers around the RNG API. Key symbols/config: `drbg_core`, `drbg_state_ops`, `drbg_state`, seed-state enum, limits helpers (`drbg_max_request_bytes()`, etc.), test wrappers, and type/strength flags (`DRBG_CTR`, `DRBG_HASH`, `DRBG_STRENGTH256`, etc.). Dependencies/integration: ties together crypto hash/skcipher/rng backends, FIPS state, entropy sources, workqueues, and internal DRBG strings. Risks/study notes: this is stateful and concurrency-sensitive (`drbg_mutex`), exposes both operational and test-only paths, and contains several size/limit helpers whose exact values enforce SP800-90A bounds or reduced kernel-friendly substitutes.

## `sources/bpf-next/include/crypto/ecc_curve.h`
Purpose: elliptic-curve metadata and point representation for ECC/ECDH code. Key symbols/config: `ecc_point`, `ecc_curve`, `ecc_get_curve()`, and `ecc_get_curve25519()`. Dependencies/integration: provides curve lookup and domain parameter access for higher-level ECC code. Risks/study notes: comments note that `p` may include appended Barrett-reduction `mu`, so consumers must know the representation, not treat arrays as pure field elements blindly.

## `sources/bpf-next/include/crypto/ecdh.h`
Purpose: helper struct and encode/decode routines for ECDH private keys passed via the KPP API. Key symbols/config: NIST curve IDs, `struct ecdh`, and `crypto_ecdh_{key_len,encode_key,decode_key}`. Dependencies/integration: analogous to `dh.h`, but for packed ECDH secrets used with `crypto_kpp_set_secret()`. Risks/study notes: only private key bytes are modeled here, not public points or curve choice in the struct, so curve selection must come from the surrounding algorithm context.

## `sources/bpf-next/include/crypto/engine.h`
Purpose: crypto-engine abstraction for queuing hardware-backed requests behind a common scheduler/worker model. Key symbols/config: `crypto_engine_op`, engine-specialized alg wrappers for AEAD/AHASH/AKCIPHER/KPP/SKCIPHER, request transfer/finalize helpers, engine lifecycle functions, and batch register/unregister APIs. Dependencies/integration: hardware drivers wrap their algorithm structs in these engine types and hand requests to a `crypto_engine`. Risks/study notes: request completion must flow through the matching `crypto_finalize_*()` helper, and queue/retry behavior is hidden in the engine object rather than the alg implementations.

## `sources/bpf-next/include/crypto/gcm.h`
Purpose: shared GCM/AES-GCM helpers, validation rules, and prepared context definition. Key symbols/config: IV sizes for plain/RFC4106/RFC4543 profiles, authsize and IPsec associated-data validators, `aesgcm_ctx`, `aesgcm_expandkey()`, and buffer-level encrypt/decrypt helpers. Dependencies/integration: combines `crypto/aes.h` prepared keys with `crypto/gf128hash.h` GHASH support. Risks/study notes: authsize validation differs between generic GCM and RFC4106, and IPsec helpers require associated-data lengths of exactly 16 or 20 bytes.

## `sources/bpf-next/include/crypto/gf128hash.h`
Purpose: prepared-key and streaming-context API for GHASH and POLYVAL over GF(2^128). Key symbols/config: `polyval_elem`, `ghash_key`, `polyval_key`, `ghash_ctx`, `polyval_ctx`, key preparation helpers, init/import/export helpers, update/final APIs, and one-shot wrappers. Dependencies/integration: depends on `ghash.h` constants and carries arch-specific prepared-key layouts for optimized implementations. Risks/study notes: GHASH and POLYVAL use different bit/byte conventions; the header stores GHASH accumulators internally in POLYVAL format for implementation convenience, so conversions are part of the hidden contract.

## `sources/bpf-next/include/crypto/gf128mul.h`
Purpose: low-level GF(2^128) multiplication utilities for GCM/XTS-style code across several field encodings. Key symbols/config: generic multiply `gf128mul_lle()`, inline multiply-by-`x` helpers for `lle`/`bbe`/`ble`, table-backed `gf128mul_64k` support, and extensive comments on representation conventions. Dependencies/integration: builds on `b128ops.h`, byte order helpers, and slab allocation for table initialization. Risks/study notes: the biggest hazard is representation mismatch (`lle`, `bbe`, `ble` are not interchangeable); the comments are effectively part of the API contract.

## `sources/bpf-next/include/crypto/ghash.h`
Purpose: shared GHASH block/digest size constants. Key symbols/config: `GHASH_BLOCK_SIZE`, `GHASH_DIGEST_SIZE`. Dependencies/integration: imported by GHASH/GCM implementations and the higher-level `gf128hash.h` layer. Risks/study notes: none beyond its role as a central constant definition.

## `sources/bpf-next/include/crypto/hash.h`
Purpose: the main kernel hash API, covering asynchronous hashes (`ahash`) and synchronous hashes (`shash`), their algorithm structs, requests, allocation helpers, and execution wrappers. Key symbols/config: `ahash_request`, `ahash_alg`, `shash_desc`, `shash_alg`, `crypto_ahash`, `crypto_shash`, request/descriptor stack macros, request flags for SG vs virtual input, and the many `crypto_{a,sh}hash_*` helpers for alloc, setkey, update/final, export/import, and callback setup. Dependencies/integration: tightly coupled to the generic crypto transform layer, scatterlists, async request framework, and slab allocation; also bridges shash-backed ahash implementations through `using_shash`. Risks/study notes: buffer sizing is split across digestsize/statesize/descsize/reqsize, async requests can be virtual-address or SG-backed, and stack helper macros may allocate large objects; callers must match sync vs async semantics carefully.

## `sources/bpf-next/include/crypto/hash_info.h`
Purpose: central mapping from hash algorithm IDs to names and digest sizes. Key symbols/config: digest-size macros for algorithms not defined elsewhere and extern tables `hash_algo_name[]` and `hash_digest_size[]`. Dependencies/integration: ties kernel-private hash headers together with `uapi/linux/hash_info.h` enum IDs. Risks/study notes: correctness depends on the extern arrays matching the UAPI enum ordering exactly.

## `sources/bpf-next/include/crypto/hmac.h`
Purpose: shared HMAC pad-byte constants. Key symbols/config: `HMAC_IPAD_VALUE` and `HMAC_OPAD_VALUE`. Dependencies/integration: used by HMAC implementations and helpers to build inner/outer padded keys. Risks/study notes: minimal constant header; no API surface beyond the two byte values.
