## `sources/bpf-next/lib/crypto/powerpc/aesp8-ppc.pl`
Perl perlasm generator for POWER8 AES/CTR/CBC/XTS code, parameterized by `32|64` and endianness, emitting symbols such as `aes_p8_set_encrypt_key`, `aes_p8_{en,de}crypt`, `aes_p8_cbc_encrypt`, `aes_p8_ctr32_encrypt_blocks`, and XTS helpers. It depends on `ppc-xlate.pl`, VSX/VMX/PowerISA 2.07 crypto ops, and embeds endian-rewrite rules (`le?`, `be?`, `?vperm` etc.); integration risk is very high because kernel CTR intentionally diverges from upstream `ctr32` semantics and uses 128-bit counter increments (`vadduqm`), while many fast paths juggle unaligned loads/stores, ABI save/restore, and hand-managed round-key scratch on stack.

## `sources/bpf-next/lib/crypto/powerpc/chacha-p10le-8x.S`
POWER10 little-endian ChaCha20 assembly processing 8 blocks in parallel, with `QT_loop_8x`, `QT_loop_4x`, `TP_4x`, `Add_state`, and `Write_256` macros plus `chacha_p10le_8x`. It depends on VSX/VMX save-restore, TOC-loaded permutation constants `permx`, and the caller supplying `state/dst/src/len/nrounds`; main risks are heavy register pressure, nontrivial block/counter choreography, and correctness sensitivity around transpose/writeback paths and the 8x-to-4x fallback split.

## `sources/bpf-next/lib/crypto/powerpc/chacha.h`
Architecture glue that exposes `chacha_p10le_8x`, gates it behind static key `have_p10`, and wraps execution with `vsx_begin()/vsx_end()` using `enable_kernel_vsx()`. It integrates into generic ChaCha via `chacha_crypt_arch()` and `chacha_mod_init_arch()`, chunking work to `SZ_4K`; risk is mostly execution-context handling and correct counter advancement after `chacha_p10_do_8x()` updates `state->x[12]`.

## `sources/bpf-next/lib/crypto/powerpc/curve25519-ppc64le_asm.S`
PPC64LE hand-written finite-field/X25519 primitives: `x25519_fe51_mul`, `x25519_fe51_sqr`, `x25519_fe51_mul121666`, `x25519_fe51_sqr_times`, `x25519_fe51_frombytes`, `x25519_fe51_tobytes`, and `x25519_cswap`. It operates on 5x51-bit limbs with shared reduction logic at `.Lfe51_reduce`; integration role is low-level arithmetic for the C Montgomery ladder, and risks center on constant-time properties, limb reduction correctness, and serialization/parsing edge cases.

## `sources/bpf-next/lib/crypto/powerpc/curve25519.h`
C wrapper for the PPC64LE X25519 backend, defining `fe51`, mapping `fmul/fsqr/fmul121666`, providing `fadd`, `fsub`, aligned `fe51_frombytes()`, inversion `finv()`, full ladder `curve25519_fe51()`, and exported `curve25519_{arch,base_arch}`. Dependencies are the asm helpers plus generic constants like `curve25519_base_point`; study focus should be the RFC7748 ladder flow, scalar clamping, and how `x25519_cswap()` is used to keep the loop branchless on secrets.

## `sources/bpf-next/lib/crypto/powerpc/gf128hash.h`
POWER GHASH/POLYVAL dispatch layer using static key `have_vec_crypto`, exporting prepare/mul/blocks arch hooks and falling back to generic polynomial routines when SIMD is unavailable. It depends on VSX enable/disable, `gcm_init_p8/gcm_gmult_p8/gcm_ghash_p8`, endian conversion helpers (`ghash_key_to_polyval`, `polyval_acc_to_ghash`), and CPU feature probes; risk is mostly format conversion correctness and safe SIMD use under preemption/pagefault constraints.

## `sources/bpf-next/lib/crypto/powerpc/ghashp8-ppc.pl`
Perlasm generator for PowerISA 2.07 GHASH, producing `gcm_init_p8`, `gcm_gmult_p8`, and `gcm_ghash_p8` using `vpmsumd` carryless multiply and endian-dependent load/store shuffles. It depends on `ppc-xlate.pl` and VSX crypto instructions; key study points are the precomputed 4-entry `htable` layout and the two-phase reduction with `xC2`, while risk lies in endian rewriting and Xi/H table byte-order conventions matching the C wrapper.

## `sources/bpf-next/lib/crypto/powerpc/md5-asm.S`
Scalar PPC MD5 transform implementing `_GLOBAL(ppc_md5_transform)` with macro-expanded rounds `R_00_15`, `R_16_31`, `R_32_47`, and `R_48_63`. It depends on PPC ABI helpers and endian-specific word loading macros; integration is straightforward block compression, with risks limited to rotate/add constant correctness and block pointer handling differences between big- and little-endian builds.

## `sources/bpf-next/lib/crypto/powerpc/md5.h`
Thin glue that declares `ppc_md5_transform()` and routes `md5_blocks()` directly to it. Dependency surface is minimal; primary study note is that all arch behavior lives in the assembly, so correctness/performance review belongs there.

## `sources/bpf-next/lib/crypto/powerpc/poly1305-p10le_64.S`
Large POWER10 little-endian Poly1305 backend with two strategies: a 4-block VSX/vector path `poly1305_p10le_4blocks` using 26-bit limbs and precomputed `r^n` vectors, plus scalar/VSX 64-bit helpers `poly1305_64s` and `poly1305_emit_64`. It depends on TOC constants `rmask/cnum`, extensive save/restore macros, and internal helpers like `do_mul`, `Poly1305_init_64`, `Carry_reduction`; risks are high due to limb packing/unpacking, mixed vector-scalar arithmetic, and subtle final reduction/emission logic.

## `sources/bpf-next/lib/crypto/powerpc/poly1305.h`
Dispatch layer for the POWER10 Poly1305 backend, enabling static key `have_p10`, wrapping VSX use, and splitting work between `poly1305_p10le_4blocks`, `poly1305_64s`, and generic fallbacks. It depends on kernel unaligned helpers and generic Poly1305 state layout; main risks are correct handling of remaining blocks and ensuring `poly1305_emit_64()` only runs when state layout matches the asm expectations.

## `sources/bpf-next/lib/crypto/powerpc/sha1-powerpc-asm.S`
Generic PPC SHA-1 block transform `powerpc_sha_transform`, using macro-rolled register rotation (`RA/RB/...`) and 16-word schedule reuse across 80 rounds. Dependencies are standard PPC asm helpers and endian-aware `LWZ`; integration role is the non-SPE fallback in `sha1.h`, with risks concentrated in schedule update macros and the manual final state accumulation.

## `sources/bpf-next/lib/crypto/powerpc/sha1-spe-asm.S`
SPE-optimized SHA-1 transform `ppc_spe_sha1_transform` using SPE packed ops/macros to process blocks while explicitly saving/restoring SPE state. It depends on `PPC_SPE_SHA1_K` constants and kernel SPE enablement from the C wrapper; risk areas are context-save hygiene, endian load differences, and keeping the packed schedule/round macros aligned with SHA-1 semantics.

## `sources/bpf-next/lib/crypto/powerpc/sha1.h`
Selects between SPE and scalar SHA-1 backends, defining `spe_begin()/spe_end()` and limiting preempt-disabled work via `MAX_BYTES` when `CONFIG_SPE` is set. Integration is conventional but context-sensitive; the main study note is how the header bounds latency while still batching blocks efficiently.

## `sources/bpf-next/lib/crypto/powerpc/sha256-spe-asm.S`
SPE SHA-256 compressor `ppc_spe_sha256_transform`, with macros `R_LOAD_W` and `R_CALC_W` interleaving round execution and schedule expansion using SPE vector ops and an in-file `PPC_SPE_SHA256_K` table. It depends on SPE save/restore discipline and endian-aware data loads; risks are similar to the SHA-1 SPE path but amplified by more complex schedule math and control flow around `CMP_KC_LOOP`.

## `sources/bpf-next/lib/crypto/powerpc/sha256.h`
Simple SPE wrapper for SHA-256 that chunks work to `MAX_BYTES`, enables/disables SPE around `ppc_spe_sha256_transform()`, and otherwise leaves algorithm details to assembly. Key integration concern is execution-context safety rather than algorithm selection.

## `sources/bpf-next/lib/crypto/riscv/aes-riscv64-zvkned.S`
RISC-V vector AES single-block encrypt/decrypt implementation using Zvkned and shared `aes-macros.S`; `aes_encrypt_zvkned` and `aes_decrypt_zvkned` select 128/192/256-bit schedules via `aes_begin`. Dependencies are RV64 vector crypto extensions and the external macro file; risk is low-to-moderate, mainly around key-length dispatch and correctness of macro contract with `key_len`.

## `sources/bpf-next/lib/crypto/riscv/aes.h`
RISC-V AES dispatch layer, exposing Zvkned encrypt/decrypt, always using generic key expansion, and selecting accelerated block ops when `have_zvkned` and `may_use_simd()` are true. Important detail: decrypt fast path consumes normal round keys while generic fallback uses inverse round keys, so both key schedules must remain available.

## `sources/bpf-next/lib/crypto/riscv/chacha-riscv64-zvkb.S`
RISC-V vector ChaCha implementation `chacha_zvkb` processing a variable number of 64-byte blocks with `vsetvli`, segmented loads/stores, and vectorized quarter rounds over `v0-v31`. It depends on Zvkb rotates and vector memory ops; study should focus on how `VL` controls per-iteration batching and how only `state->x[12]` is written back, with risk around partial-tail handling delegated to the C wrapper.

## `sources/bpf-next/lib/crypto/riscv/chacha.h`
Dispatch wrapper for RISC-V ChaCha using static key `use_zvkb`, `crypto_simd_usable()`, and `kernel_vector_begin/end()`. It processes full blocks with `chacha_zvkb()` and handles a tail by copying into a stack `block_buffer`; risk is low but includes stack-buffer correctness and ensuring the state counter advances exactly once for tail processing.

## `sources/bpf-next/lib/crypto/riscv/gf128hash.h`
RISC-V GHASH arch glue that stores both POLYVAL (`key->h`) and raw GHASH (`key->h_raw`) key formats, then dispatches block processing to `ghash_zvkg()` when `have_zvkg` and SIMD are available. Integration risk is chiefly representation conversion correctness between GHASH and POLYVAL plus secure temporary handling of `ghash_acc`.

## `sources/bpf-next/lib/crypto/riscv/ghash-riscv64-zvkg.S`
Minimal Zvkg-based GHASH core `ghash_zvkg` that loads accumulator/key, iterates over 16-byte blocks with `vghsh.vv`, and stores the updated accumulator. It depends on VLEN>=128 and caller-guaranteed `nblocks > 0`; the main study note is its intentionally tiny surface area, which pushes all format/policy work into the C wrapper.

## `sources/bpf-next/lib/crypto/riscv/poly1305-riscv.pl`
Cryptogams-style generator for RISC-V Poly1305 with separate 64-bit and 32-bit paths, CHERI-aware instruction rewriting, and emitted symbols `poly1305_init`, `poly1305_blocks`, and `poly1305_emit`. Important configuration knobs are `__riscv_misaligned_fast`, `__CHERI_PURE_CAPABILITY__`, and xlen-specific macros; risks are endian/alignment correctness, mixed carry logic across xlen variants, and the extra text-rewrite layer that mutates opcodes/register classes at emit time.

## `sources/bpf-next/lib/crypto/riscv/poly1305.h`
Header exposing the RISC-V Poly1305 asm ABI only: `poly1305_block_init`, `poly1305_blocks`, and `poly1305_emit`. It has no dispatch logic here, so integration assumptions about state layout and fallback selection must be satisfied elsewhere.

## `sources/bpf-next/lib/crypto/riscv/sha256-riscv64-zvknha_or_zvknhb-zvkb.S`
RISC-V vector SHA-256 transform using `vsha2cl/vsha2ch/vsha2ms`, preloaded constants `K256`, and 4-round/16-round macros that pipeline message scheduling through `W0-W3`. It depends on either `Zvknha` or `Zvknhb` plus `Zvkb`; risks are mainly state-lane ordering (`{f,e,b,a}` / `{h,g,d,c}` index loads), endian swaps, and the correctness of the `vmerge`-based schedule update.

## `sources/bpf-next/lib/crypto/riscv/sha256.h`
Thin dispatch layer for the RISC-V SHA-256 vector backend using static key `have_extensions` and vector begin/end wrappers. Integration role is standard arch selection; the feature gate explicitly accepts either `ZVKNHA` or `ZVKNHB` plus `ZVKB` and `VLEN>=128`.

## `sources/bpf-next/lib/crypto/riscv/sha512-riscv64-zvknhb-zvkb.S`
Vector SHA-512 transform for RISC-V, using LMUL=2 registers, on-the-fly constant loads from `K512`, and `vsha2cl/vsha2ch/vsha2ms` macros over 80 rounds. It depends on `Zvknhb` and `Zvkb`; risk is moderate because the lane permutation and 64-bit schedule pipeline are compact but non-obvious, so state-layout validation is the main study target.

## `sources/bpf-next/lib/crypto/riscv/sha512.h`
RISC-V SHA-512/SHA-384 wrapper that dispatches to `sha512_transform_zvknhb_zvkb()` when vector crypto support is present. The code is simple; the important configuration is the stricter requirement for `ZVKNHB` plus `ZVKB` and `VLEN>=128`.

## `sources/bpf-next/lib/crypto/riscv/sm3-riscv64-zvksh-zvkb.S`
RISC-V vector SM3 backend `sm3_transform_zvksh_zvkb`, using `vsm3c` and `vsm3me` over 8-round chunks while keeping the whole state in LMUL=2 vectors. Dependencies are `Zvksh` and `Zvkb`; key study notes are the alternating `W0/W1` schedule evolution and final XOR with previous state, with low algorithmic risk given the direct use of dedicated SM3 instructions.

## `sources/bpf-next/lib/crypto/riscv/sm3.h`
Dispatch wrapper for the RISC-V SM3 backend, guarded by `have_extensions` and vector/SIMD usability checks. It is conventional glue; review should focus on feature probing and vector-context boundaries rather than algorithm code.

## `sources/bpf-next/lib/crypto/s390/aes.h`
s390 AES arch glue using CPACF KM instructions, with separate static keys for AES-128/192/256, raw-key storage optimization in `aes_preparekey_arch()`, helper `aes_crypt_s390()`, and generic fallback when a key size or CPU feature is unavailable. Dependencies are `asm/cpacf.h`, CPACF query/test helpers, and generic AES expansion/en/decrypt; notable risk is low, but the split between raw-key fast path and expanded-key fallback means callers must tolerate both storage strategies in the same key union.
