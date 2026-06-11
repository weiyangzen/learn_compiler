## `sources/bpf-next/crypto/twofish_common.c`
- Purpose: shared Twofish key-schedule implementation for C and assembly backends. It builds key-dependent S-boxes plus whitening/round subkeys in `struct twofish_ctx`.
- Important symbols: large static lookup tables `q0`, `q1`, `mds`, `poly_to_exp`, `exp_to_poly`, `calc_sb_tbl`; macro families `CALC_S`, `CALC_SB_*`, `CALC_K*`; exported entrypoints `__twofish_setkey()` and `twofish_setkey()`.
- Dependencies/integration: depends on `crypto/twofish.h` for `struct twofish_ctx` layout and CryptoAPI glue via `crypto_tfm_ctx()`. `twofish_generic.c` reuses this key setup.
- Risks: heavy macro expansion makes control/data flow hard to audit; key length validation only checks multiples of 8, so accepted lengths are effectively 16/24/32 because later code assumes enough bytes; correctness is table-driven and fragile to any table corruption or endian mistakes in context layout.
- Study notes: the comments are unusually valuable here; they explain the RS/MDS finite-field math and why tables are duplicated/unrolled. The 256-bit path computes extra S-vector words and uses deeper `q0/q1` nesting.

## `sources/bpf-next/crypto/twofish_generic.c`
- Purpose: generic software ECB-style single-block encrypt/decrypt implementation for the Linux CryptoAPI `twofish` cipher.
- Important symbols: round macros `G1`, `G2`, `ENCROUND`, `DECROUND`, cycle macros `ENCCYCLE`/`DECCYCLE`, packing helpers `INPACK`/`OUTUNPACK`, block functions `twofish_encrypt()` and `twofish_decrypt()`, and registered `crypto_alg alg`.
- Dependencies/integration: consumes the S-boxes/whitening/round keys initialized by `twofish_setkey()` from `twofish_common.c`; uses `get_unaligned_le32()`/`put_unaligned_le32()` and CryptoAPI registration in `module_init`.
- Risks: macro-heavy round logic is easy to misread; algorithm registration is for `CRYPTO_ALG_TYPE_CIPHER`, so callers need a mode wrapper for IV/chaining; comments say “Encryption Feistel cycles” in decrypt path too, which is harmless but slightly misleading.
- Study notes: whitening uses `ctx->w[0..7]`, round subkeys use `ctx->k[]`, and the output word order is swapped (`c,d,a,b`) per Twofish structure.

## `sources/bpf-next/crypto/wp512.c`
- Purpose: generic Whirlpool hash implementation, registering `wp512`, `wp384`, and `wp256` shash algorithms.
- Important symbols: `struct wp512_ctx` with `bitLength[32]` and 512-bit chaining state, 8 large T-tables `C0..C7`, round constants `rc`, core transform `wp512_process_buffer()`, length helper `wp512_add_length()`, and finalizers `wp512_finup()`, `wp384_finup()`, `wp256_finup()`.
- Dependencies/integration: hooks into `crypto_register_shashes()`. Uses `get_unaligned_be64()`/`cpu_to_be64()` because the implementation keeps Whirlpool’s big-endian table convention.
- Risks: `wp512_update()` only processes full 64-byte blocks and returns the remainder length instead of buffering it itself; this relies on `CRYPTO_AHASH_ALG_BLOCK_ONLY` semantics and correct caller behavior. The huge static tables dominate code/data size. `__no_kmsan_checks` suppresses sanitizer checking in the core transform.
- Study notes: compression is Miyaguchi-Preneel (`hash ^= state ^ block`), not Merkle-Damgard-with-plain-ciphertext. The 384/256 variants are simple truncations of the 512-bit final digest.

## `sources/bpf-next/crypto/xcbc.c`
- Purpose: CryptoAPI template implementing XCBC-MAC over an arbitrary 16-byte block cipher.
- Important symbols: fixed subkey seed array `ks`, `struct xcbc_tfm_ctx` holding child cipher plus two derived constants, `crypto_xcbc_digest_setkey()`, block-only `update`/`finup`, and template constructor `xcbc_create()`.
- Dependencies/integration: builds a shash instance from a spawned `crypto_cipher`; requires `alg->cra_blocksize == 16`; registered as template `xcbc`, so users instantiate forms like `xcbc(aes)`.
- Risks: global `ks` is mutable `static u_int32_t` instead of `const`; not functionally wrong here but unnecessary. Update/finup assume block-only calling convention and do no internal buffering. Security depends entirely on correct child-cipher key setup and blocksize enforcement.
- Study notes: `setkey()` derives K1/K2/K3 by encrypting three constant blocks under the input key, then rekeys the child cipher with derived `key1`, matching XCBC construction.

## `sources/bpf-next/crypto/xctr.c`
- Purpose: XCTR mode implementation for 16-byte block ciphers, intended for HCTR2-style usage.
- Important symbols: `crypto_xctr_crypt_final()`, `crypto_xctr_crypt_segment()`, `crypto_xctr_crypt_inplace()`, shared `crypto_xctr_crypt()`, and template constructor `crypto_xctr_create()`.
- Dependencies/integration: uses `skcipher_alloc_instance_simple()` to wrap a simple cipher backend; requires 16-byte block size and exposes stream-cipher semantics by setting `inst->alg.base.cra_blocksize = 1`.
- Risks: counter is only a 32-bit little-endian word XORed into the IV, so maximum safe stream length is bounded by counter space; no explicit overflow guard is visible. The mode mutates `walk->iv` in place and XORs the counter in/out each iteration, which is correct but easy to break in refactors.
- Study notes: unlike CTR, the counter is XORed with IV instead of added to it. The code special-cases inplace vs separate src/dst to avoid overwrite hazards and extra temporary copies.

## `sources/bpf-next/crypto/xts.c`
- Purpose: XTS mode template for 16-byte block ciphers, including ciphertext stealing for non-block-multiple lengths.
- Important symbols: `xts_tfm_ctx`, `xts_request_ctx`, `xts_setkey()`, tweak walkers `xts_xor_tweak_pre/post()`, CTS helpers `xts_cts_final()`/`xts_cts_done()`, request setup `xts_init_crypt()`, and template constructor `xts_create()`.
- Dependencies/integration: composes a spawned skcipher child plus a separate spawned `crypto_cipher` for tweak generation; uses `gf128mul_x_ble()` and `le128_xor()` from the XTS/GF128 helpers; exported as template `xts`.
- Risks: accepts only ciphers with 16-byte blocks and zero IV size; naming logic is brittle and depends on an `ecb(...)` backend name. CTS path is subtle, especially the different tweak advancement rules for encrypt vs decrypt near the tail block.
- Study notes: data cipher uses key1, tweak cipher uses key2. The implementation avoids temporary full-buffer copies by XORing tweak masks before and after child ECB encryption/decryption.

## `sources/bpf-next/crypto/xxhash_generic.c`
- Purpose: thin CryptoAPI shash wrapper around the kernel’s `lib/xxhash` 64-bit implementation.
- Important symbols: `xxhash64_tfm_ctx.seed`, `xxhash64_desc_ctx.xxhstate`, `xxhash64_setkey()`, incremental `init/update/final`, and one-shot `xxhash64_digest()`.
- Dependencies/integration: uses `linux/xxhash.h` primitives `xxh64_reset/update/digest` and registers one shash algorithm named `xxhash64`.
- Risks: this is a non-cryptographic hash exposed through the crypto API namespace; callers could misuse it for security-sensitive integrity if they ignore the algorithm family. Optional key is just a 64-bit seed, not a MAC key.
- Study notes: output is little-endian via `put_unaligned_le64()`, and the block size is the library’s 32-byte internal stripe size, not a cryptographic block size.

## `sources/bpf-next/crypto/zstd.c`
- Purpose: asynchronous compression (`acomp`) wrapper for Zstandard, supporting streaming compression and decompression over scatterlists.
- Important symbols: `struct zstd_ctx` with shared compression/decompression workspace, stream pool `zstd_streams`, `zstd_compress[_one]`, `zstd_decompress[_one]`, and registered `acomp_alg zstd_acomp`.
- Dependencies/integration: uses kernel Zstd APIs (`zstd_init_cstream`, `zstd_compress_stream`, `zstd_end_stream`, `zstd_init_dstream`, etc.) plus `acomp_walk_*` helpers. Stream contexts are allocated through `crypto_acomp_alloc_streams()`.
- Risks: maximum supported window/input size is capped at `2^18` via `ZSTD_MAX_WINDOWLOG`; larger frames may fail. Error translation is coarse (`-EINVAL`, `-EIO`, `-ENOSPC`). Global stream-pool initialization is mutex-protected, but steady-state stream use relies on `crypto_acomp_lock_stream_bh()`.
- Study notes: there is a fast path for fully contiguous single-segment src+dst (`*_one` helpers). Workspace is a flexible array sized to the max of compression and decompression stream bounds.

## `sources/bpf-next/drivers/Kconfig`
- Purpose: top-level Kconfig menu for device drivers; it orders and includes all driver subsystem configuration menus.
- Important symbols/configuration: `menu "Device Drivers"`, the lone local option `config PC104`, and a long sequence of `source "drivers/.../Kconfig"` inclusions.
- Dependencies/integration: this file is purely configuration topology. Its ordering matters because some menus conceptually depend on earlier subsystems; comments document a few such constraints.
- Risks: changes here affect user-visible menu structure and symbol reachability across the whole tree. Misordering or missing `source` lines can silently hide subsystems.
- Study notes: `drivers/accel/Kconfig` is sourced after `drivers/video/Kconfig`, and the accel menu itself is additionally gated by `if DRM`.

## `sources/bpf-next/drivers/Makefile`
- Purpose: top-level build orchestration for the `drivers/` subtree.
- Important symbols/configuration: extensive `obj-y` / `obj-$(CONFIG_...)` directory lists plus ordering comments, e.g. GPIO after pinctrl, regulators/reset early, tty before char, iommu before gpu.
- Dependencies/integration: maps Kconfig symbols to subdirectory inclusion in the kernel build. `obj-$(CONFIG_DRM_ACCEL) += accel/` is the hook that activates the compute-accel subtree.
- Risks: build-order comments are there for real dependency reasons even when Kbuild itself is not a full dependency solver. Wrong ordering can create init-time or link-time regressions.
- Study notes: this file exposes how broad driver families are conditionally compiled versus always descended into (`obj-y`), which is useful when tracing why a subtree builds at all.

## `sources/bpf-next/drivers/accel/Kconfig`
- Purpose: defines the DRM-based compute acceleration framework menu and sources individual accel driver Kconfigs.
- Important symbols/configuration: `menuconfig DRM_ACCEL`, gated by `if DRM`; help text explains separate accel device nodes (`/dev/accel*`) despite DRM integration.
- Dependencies/integration: only visible when `DRM` is enabled; sources vendor/device menus including `amdxdna`, `ethosu`, `habanalabs`, `ivpu`, `qaic`, `rocket`.
- Risks: none in code terms, but this is the policy switch that exposes the whole accel framework; any dependency mistake here can make downstream drivers selectable when their subsystem assumptions are false.
- Study notes: the help text clarifies the design split: shared DRM infrastructure, separate user-space major/device namespace from GPUs.

## `sources/bpf-next/drivers/accel/Makefile`
- Purpose: Kbuild mapping from per-driver config symbols to accel subdirectories.
- Important symbols/configuration: `obj-$(CONFIG_DRM_ACCEL_AMDXDNA) += amdxdna/` and peers for other vendors.
- Dependencies/integration: entered only if the parent `drivers/Makefile` descends into `accel/`; individual objects depend on the corresponding Kconfig symbols.
- Risks: minimal; this is a manifest-like file, but a wrong symbol/subdir pairing would completely orphan a driver from the build.
- Study notes: `amdxdna` is built as one composite module from its local `Makefile`.

## `sources/bpf-next/drivers/accel/amdxdna/Kconfig`
- Purpose: configuration entry for AMD’s AI Engine/NPU accel driver.
- Important symbols/configuration: `config DRM_ACCEL_AMDXDNA` as `tristate`, requiring `AMD_IOMMU`, `DRM_ACCEL`, `PCI && HAS_IOMEM`, `X86_64`, and selecting `DRM_SCHED`, `DRM_GEM_SHMEM_HELPER`, `FW_LOADER`, `HMM_MIRROR`.
- Dependencies/integration: this is tightly bound to x86 PCI systems with IOMMU/HMM support and DRM scheduler/GEM infrastructure.
- Risks: strong dependency set suggests the driver relies on advanced memory-management features; enabling it without matching platform support should be blocked here.
- Study notes: help text explicitly targets AMD Ryzen AI 300-class integrated NPUs.

## `sources/bpf-next/drivers/accel/amdxdna/Makefile`
- Purpose: object list for the `amdxdna` module.
- Important symbols/configuration: composite `amdxdna-y := ...` list including AIE2-specific pieces (`aie2_ctx.o`, `aie2_error.o`, `aie2_message.o`, etc.), generic driver plumbing, IOMMU/mailbox/PM files, and register description objects `npu1_regs.o` through `npu6_regs.o`.
- Dependencies/integration: `obj-$(CONFIG_DRM_ACCEL_AMDXDNA) = amdxdna.o` turns the list into one module/built-in object.
- Risks: file list reveals substantial internal split between firmware messaging, scheduler/context management, PM, PCI, and register-generation support; omission or reorder within linked objects could affect symbol resolution.
- Study notes: the presence of multiple `npu*_regs.o` files suggests per-generation register metadata is compiled in rather than loaded dynamically.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_ctx.c`
- Purpose: AIE2 hardware-context lifecycle and job scheduling layer for AMD XDNA. It manages firmware contexts, DRM scheduler jobs, syncobjs, command submission, CU/debug-buffer configuration, suspend/resume, and HMM-driven memory validity handling.
- Important symbols: module param `force_cmdlist`; `struct aie2_ctx_health`; job refcount helpers `aie2_job_release/put`; scheduler callbacks `aie2_sched_job_run/free/timedout`; context lifecycle `aie2_hwctx_init/fini`, `aie2_hwctx_suspend/resume`; command submit path `aie2_cmd_submit()`; resource helpers `aie2_hwctx_col_list()`, `aie2_alloc_resource()`, `aie2_release_resource()`.
- Dependencies/integration: tightly coupled to DRM scheduler (`drm_sched_*`), GEM BOs, syncobjs/fences, XDNA mailbox messaging (`aie2_execbuf`, `aie2_cmdlist_*`, `aie2_sync_bo`, `aie2_config_debug_bo`), PM reference tracking, XRS resource allocator, and HMM/mmu interval invalidation.
- Risks: concurrency is complex: `dev_lock`, `io_lock`, semaphore `job_sem`, syncobj chains, notifier lock, and async fence completion all interact. Timeout recovery destroys/recreates firmware contexts, which is robust but expensive and easy to race. `aie2_populate_range()` retries on invalidated mappings and depends on HMM semantics being exact.
- Study notes: command submission is reservation-aware and adds write fences to every BO. The design uses one firmware mailbox channel per hardware context plus a DRM scheduler entity. `force_cmdlist=true` means even single execbufs usually go through command-list packaging.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_error.c`
- Purpose: async AIE error-event ingestion and decoding. It allocates per-column async event buffers, registers them with firmware, decodes raw error records, updates last-error state, and re-arms event delivery.
- Important symbols: `struct async_event` / `async_events`, XAIE-derived enums and lookup tables mapping event IDs to `aie_error_category`, worker `aie2_error_worker()`, registration callback `aie2_error_async_cb()`, setup/teardown `aie2_error_async_events_alloc/free()`, and query helper `aie2_get_array_async_error()`.
- Dependencies/integration: uses AIE2 message registration (`aie2_register_asyn_event_msg()`), DMA/message buffers from `aie2_alloc_msg_buffer()`, a per-device ordered workqueue, and device error-report storage `ndev->last_async_err`.
- Risks: event decoding tables are hardcoded protocol knowledge; firmware changes would silently misclassify errors. The worker re-registers async events after processing, so failures there can permanently stop reporting. `err_col` is stored in a 32-bit bitmap, assuming fewer than 32 columns.
- Study notes: this code intentionally ports device-specific XAIE metadata into the driver rather than querying it. `MAX_AIE2_STATUS_CODE` is also used as a local “uninitialized/idle” sentinel in `resp.status`.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_message.c`
- Purpose: firmware mailbox messaging layer for AIE2. It builds management/exec request payloads, allocates DMA-visible buffers, creates/destroys firmware contexts and channels, maps host buffers, queries telemetry/status/version data, and formats command-list slots.
- Important symbols: `aie2_send_mgmt_msg_wait()`, `aie2_alloc_msg_buffer()/free_msg_buffer()`, context ops `aie2_create_context()/destroy_context()`, query ops (`aie2_query_*`, `aie2_get_runtime_cfg`, `aie2_set_runtime_cfg`), async event registration, CU config `aie2_config_cu()`, execution ops `aie2_execbuf()`, `aie2_cmdlist_single_execbuf()`, `aie2_cmdlist_multi_execbuf()`, and the selectable `legacy_exec_message_ops` vs `npu_exec_message_ops`.
- Dependencies/integration: built on the mailbox layer (`xdna_mailbox_*`), GEM BO address helpers, firmware protocol structs/macros from `aie2_msg_priv.h`, and hardware-context/job objects from the scheduler layer.
- Risks: protocol coupling is very tight; all struct sizes/packing/field encodings must match firmware. Command-list slot filling enforces homogeneous op types inside a chain and has many size checks, but any mismatch in BO payload layout would be catastrophic. Management channel teardown on timeout (`-ETIME`) is aggressive.
- Study notes: `aie2_msg_init()` selects a different message-format vtable depending on `AIE2_NPU_COMMAND` support. Legacy and NPU paths share high-level control flow but differ in chain slot wire format and opcode mapping.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_msg_priv.h`
- Purpose: private wire-protocol definition header for AIE2 firmware messaging.
- Important symbols/configuration: opcode enum `aie2_msg_opcode`, status enum `aie2_msg_status`, packed request/response structs for context lifecycle, telemetry, exec buffers, runtime config, async events, command chains, debug BO sync/config, and app health. Also defines constants like `MAX_CHAIN_CMDBUF_SIZE`, `MAX_NUM_CUS`, `PRIORITY_*`, `EXEC_NPU_TYPE_*`.
- Dependencies/integration: consumed directly by `aie2_message.c`, `aie2_error.c`, and context-management code; field layouts must match firmware ABI exactly.
- Risks: this is ABI-critical. Many structs are `__packed`, variable-length payload conventions are encoded manually, and magic opcode/status values are stable contract points. A host/firmware version skew here would manifest as broken mailbox transactions rather than compile errors.
- Study notes: the header clearly separates management, execution, async-event, and health-report message families. It also exposes which features are protocol-level concepts versus host-only policy, e.g. command-chain slot formats and telemetry type taxonomy.
