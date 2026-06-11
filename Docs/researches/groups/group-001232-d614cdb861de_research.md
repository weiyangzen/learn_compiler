## `sources/bpf-next/drivers/crypto/ccree/cc_hash.c`
- Purpose: main CryptoCell async hash/MAC implementation. It wires Linux `ahash` operations to hardware descriptor sequences for plain hash, HMAC, AES-XCBC-MAC, and AES-CMAC, plus SRAM initialization and algorithm registration.
- Important symbols: `struct cc_hash_ctx` is the per-tfm state with cached initial/intermediate digests, mapped DMA buffers, key material, algorithm mode, and HMAC/MAC flags. `struct ahash_req_ctx` comes from `cc_hash.h` and holds per-request buffers and DMA state. `driver_hash[]` is the algorithm template table that drives registration.
- Core flow: `cc_hash_init()` seeds request state, `cc_hash_update()` restores digest/length and persists updated state, `cc_do_finup()` handles both `final` and `finup`, and `cc_hash_digest()` builds the one-shot path. MAC paths parallel this via `cc_mac_update/final/finup/digest`.
- Hardware integration: descriptors are built with helpers from `cc_hw_queue_defs.h`; requests are submitted through `cc_send_request()` / `cc_send_sync_request()`. Initial digest constants and hash-length constants are copied into on-device SRAM via `cc_init_hash_sram()` and later addressed with `cc_larval_digest_addr()` / `cc_digest_len_addr()`.
- Key setup: `cc_hash_setkey()` derives HMAC ipad/opad states in hardware, including hashing oversized keys first. `cc_xcbc_setkey()` derives K1/K2/K3 by AES-encrypting fixed constants. `cc_cmac_setkey()` just stages the AES key into the mapped scratch buffer for later descriptor setup.
- Registration role: `cc_hash_alloc()` allocates SRAM, initializes constants, then registers keyed and unkeyed `ahash` algorithms subject to `min_hw_rev` and `std_body`. SHA-384/512 and SM3 are revision-gated.
- Risks: DMA mapping/unmapping and sync ordering are dense and easy to regress; endianness is algorithm-specific (`cc_set_endianity()`); `cc_hash_import()` trusts imported internal state except for a magic and partial-buffer length; `cc_pm_resume()` later reinitializes hash SRAM, so SRAM contents are a hard runtime dependency.
- Notable visible edge case: `cc_cmac_setkey()` zero-pads 24-byte AES keys to 32 bytes in CPU memory but only syncs `keylen` bytes back to device, which is a plausible cache-coherency bug for the padded tail.
- Study notes: trace `cc_set_desc()` together with buffer-manager mapping helpers to understand how DLLI vs MLLI requests are encoded. For HMAC finalization, study `cc_fin_hmac()` carefully; it switches from inner digest state to opad state and re-hashes the inner digest.

## `sources/bpf-next/drivers/crypto/ccree/cc_hash.h`
- Purpose: shared hash-layer constants, request-context layout, and public hash/SRAM helper prototypes for the CryptoCell driver.
- Important symbols: `HMAC_IPAD_CONST` / `HMAC_OPAD_CONST`; size limits such as `CC_MAX_HASH_DIGEST_SIZE`, `CC_MAX_HASH_BLCK_SIZE`, and `HASH_MAX_LEN_SIZE`; XCBC key offsets `XCBC_MAC_K1_OFFSET..K3_OFFSET`; export/import guard `CC_EXPORT_MAGIC`.
- `struct ahash_req_ctx` is the main per-request scratch area. It stores double-buffered block staging, digest/opad/result buffers, DMA addresses, MLLI metadata, current SG pointer, and `xcbc_count` for MAC update bookkeeping.
- Inline helpers `cc_hash_buf_cnt()`, `cc_hash_buf()`, `cc_next_buf_cnt()`, and `cc_next_buf()` implement the double-buffer selection logic used by the buffer manager and hash paths.
- Dependencies: includes `cc_buffer_mgr.h` for DMA-buffer types and MLLI definitions; exposed APIs are implemented in `cc_hash.c`.
- Risks: request state is large because it embeds max-size digest and block buffers for all supported algorithms; any ABI/state-size mismatch with export/import users would be subtle because the exported format is raw internal state.

## `sources/bpf-next/drivers/crypto/ccree/cc_host_regs.h`
- Purpose: register-offset and bitfield definitions for CryptoCell host-visible blocks: interrupt registers, boot/signature/version registers, host SRAM interface, and peripheral/component IDs.
- Important symbols: `CC_HOST_IRR_REG_OFFSET`, `CC_HOST_IMR_REG_OFFSET`, `CC_HOST_ICR_REG_OFFSET` for interrupt flow; `CC_HOST_BOOT_*` feature bits advertise hardware capabilities; `CC_HOST_REMOVE_INPUT_PINS_*` describe disabled engines; `CC_SRAM_*` defines the host SRAM window.
- Integration role: these macros back `CC_REG(...)` accesses elsewhere, especially request management, PM, and SRAM setup. The driver uses the bit-shift/size pairs to form masks and inspect hardware capability/interrupt status.
- Dependencies: consumed indirectly through driver register-access helpers and through request-manager interrupt decoding.
- Risks: many offsets vary by hardware generation (`*_630` vs `*_712`), so choosing the wrong register path would silently mis-detect hardware capabilities. This file is declarative only; correctness depends on callers pairing the right offset with the right revision logic.
- Study notes: keep the three interrupt registers straight: `IRR` reports status, `IMR` masks, and `ICR` clears. The boot-feature bits are useful for explaining why algorithm registration is revision-gated elsewhere.

## `sources/bpf-next/drivers/crypto/ccree/cc_hw_queue_defs.h`
- Purpose: descriptor ABI for the hardware command queue. It defines descriptor word layout, data-flow enums, setup operations, and the inline packers used by all engine submissions.
- Important symbols: `struct cc_hw_desc` is the 6-word hardware descriptor. Enums `cc_dma_mode`, `cc_flow_mode`, `cc_setup_op`, `cc_hash_conf_pad`, and `cc_hash_cipher_pad` encode most descriptor semantics.
- Key helpers: `hw_desc_init()`, `set_din_type()`, `set_dout_type()`, `set_flow_mode()`, `set_cipher_mode()`, `set_hash_cipher_mode()`, `set_setup_mode()`, `set_key_size_aes()`, `set_cipher_do()`, and `set_queue_last_ind_bit()`.
- Integration role: `cc_hash.c`, `cc_request_mgr.c`, and `cc_sram_mgr.c` all build sequences through these helpers rather than writing descriptor words directly. `set_hash_cipher_mode()` also toggles the SM3 engine via `set_aes_xor_crypto_key()`.
- Dependencies: field masks come from `cc_kernel_regs.h`; `FIELD_PREP` / `GENMASK` are used heavily to pack register-defined bit ranges.
- Risks: helpers do not validate size ranges or mode compatibility, so malformed callers can emit descriptors the hardware will accept but misinterpret. The semantics of `set_din_const()` are non-obvious because it uses the SRAM DMA mode plus a const-value flag.
- Study notes: map `WORD0..WORD5` to `CC_DSCRPTR_QUEUE_WORD0..5` in `cc_kernel_regs.h`; that makes later descriptor dumps in the request manager readable.

## `sources/bpf-next/drivers/crypto/ccree/cc_kernel_regs.h`
- Purpose: low-level register/bitfield definitions for the descriptor queue and AXI monitor blocks.
- Important symbols: `CC_DSCRPTR_QUEUE_WORD0..5_*` define the descriptor queue bit layout consumed by `cc_hw_queue_defs.h`. `CC_DSCRPTR_QUEUE_CONTENT_REG_OFFSET` and `CC_DSCRPTR_QUEUE_SRAM_SIZE_REG_OFFSET` are used by request-manager initialization and queue-space checks. `CC_AXIM_MON_COMP_*` is used to count completions.
- Integration role: this is the authoritative bitfield source for software descriptor packing and for runtime queue/AXI monitoring in `cc_request_mgr.c`.
- Dependencies: included by `cc_hw_queue_defs.h`; accessed via register helpers elsewhere.
- Risks: like `cc_host_regs.h`, it is declarative and unforgiving. A wrong field constant corrupts both queue programming and completion accounting.
- Study notes: `DSCRPTR_QUEUE_CONTENT` is used as “free slots” by the request manager, and `AXIM_MON_COMP` is sampled to recover completion counts after interrupts.

## `sources/bpf-next/drivers/crypto/ccree/cc_lli_defs.h`
- Purpose: linked-list-item layout definitions for MLLI/DLLI tables and small helpers for writing LLI entries.
- Important symbols: `DLLI_SIZE_BIT_SIZE` mirrors the 24-bit DIN size field width; `CC_MAX_MLLI_ENTRY_SIZE` caps one MLLI entry at 64 KiB minus one; `LLI_ENTRY_WORD_SIZE` / `LLI_ENTRY_BYTE_SIZE` define the 8-byte entry format.
- Helpers: `cc_lli_set_addr()` writes the low 32 bits and, on 64-bit DMA builds, the high 16 bits into word 1; `cc_lli_set_size()` writes the 16-bit size field.
- Integration role: this is the encoding layer for scatter/gather tables that `cc_hash.c` can trigger indirectly via `cc_set_desc()` when `data_dma_buf_type` is MLLI.
- Risks: entry size is only 16 bits, so large buffers must already be segmented by higher layers. The header visibly relies on `GENMASK`/`FIELD_PREP` being available from include context rather than including the bitfield header itself.
- Study notes: the address/size split explains why `CC_MAX_MLLI_ENTRY_SIZE` is smaller than the main descriptor DIN size limit.

## `sources/bpf-next/drivers/crypto/ccree/cc_pm.c`
- Purpose: runtime power-management glue for the CryptoCell device.
- Important symbols: `cc_pm_suspend()` tears down register state, sets `HOST_POWER_DOWN_EN`, and disables the clock. `cc_pm_resume()` re-enables the clock, waits for reset completion, reinitializes registers, checks TEE FIPS status, and reloads hash constants into SRAM.
- Integration role: `cc_request_mgr.c` wraps request submission with `cc_pm_get()` / `cc_pm_put_suspend()` so hardware stays powered across queued and backlogged work.
- Dependencies: uses driver register helpers, clock APIs, reset completion logic, `cc_init_hash_sram()`, and `cc_tee_handle_fips_error()`.
- Risks: `cc_pm_resume()` ignores the return value of `cc_init_hash_sram()`, so SRAM reinitialization failure would be silent. Resume correctness depends on SRAM constants being rebuilt every time.
- Study notes: the PM layer does not re-register algorithms; it restores runtime device state only.

## `sources/bpf-next/drivers/crypto/ccree/cc_pm.h`
- Purpose: PM public interface and `CONFIG_PM` stubs.
- Important symbols: `CC_SUSPEND_TIMEOUT` and the exported `cc_pm_get()` / `cc_pm_put_suspend()` pair; `ccree_pm` is only declared when PM is enabled.
- Integration role: lets request and driver code take/release runtime PM references without `#ifdef` clutter.
- Risks: callers using the stubs under `!CONFIG_PM` get no protection against device power state assumptions, so correctness depends on platform configuration matching driver expectations.
- Study notes: this header is intentionally thin; almost all behavior lives in `cc_pm.c`.

## `sources/bpf-next/drivers/crypto/ccree/cc_request_mgr.c`
- Purpose: central submission/completion engine for CryptoCell requests. It manages the software ring, hardware queue occupancy, backlog queueing, synchronous waits, and interrupt-driven completion dispatch.
- Important symbols: `struct cc_req_mgr_handle` owns queue accounting, locks, dummy completion DMA buffer, backlog list, and deferred completion machinery. `struct cc_bl_item` stores backlogged requests plus copied descriptors.
- Submission path: `cc_send_request()` is the async entry point with optional backlog; `cc_send_sync_request()` adds an artificial completion descriptor and waits on a completion; `send_request_init()` is a stripped-down init-time path used before the normal async framework.
- Queue logic: `cc_queues_status()` checks SW ring space and polls `DSCRPTR_QUEUE_CONTENT` for hardware space. `cc_do_send_request()` enqueues the request in software, issues `wmb()`, writes descriptors, optionally appends the dummy completion descriptor, and decrements tracked free slots.
- Completion path: `complete_request()` schedules deferred handling; `comp_handler()` clears interrupts, samples AXI completion counts, drains completed requests through `proc_completions()`, unmasks completion IRQs, then tries to submit backlog entries with `cc_proc_backlog()`.
- Power integration: every submitted request takes a PM reference in `cc_send_request()` / `cc_send_sync_request()`, and `proc_completions()` releases one via `cc_pm_put_suspend()` after invoking the request callback.
- CPP handling: `cc_cpp_int_masks` and `cc_cpp_int_mask()` map per-slot abort interrupts to completion status for “CPP” requests; non-CPP requests complete with `rc = 0`.
- Risks: `cc_enqueue_backlog()` unconditionally calls `tasklet_schedule(&mgr->comptask)` even though `comptask` is absent when `COMP_IN_WQ` is enabled; that is a visible configuration/compile hazard. `cc_send_sync_request()` ignores interruption return from `wait_for_completion_interruptible()` while waiting for queue space. Queue accounting assumes the hardware-reported content register semantics match the local `q_free_slots` bookkeeping exactly.
- Study notes: read this together with `cc_hw_queue_defs.h` and the ISR bits in `cc_host_regs.h`. The “dummy completion descriptor” explains how synchronous flows reuse the same completion machinery as async requests.

## `sources/bpf-next/drivers/crypto/ccree/cc_request_mgr.h`
- Purpose: request-manager public API.
- Important symbols: init/fini entry points, async `cc_send_request()`, sync `cc_send_sync_request()`, init-only `send_request_init()`, and `complete_request()` for IRQ-side completion scheduling.
- Integration role: this is the submission boundary used heavily by `cc_hash.c` and SRAM initialization code.
- Dependencies: pulls in `cc_hw_queue_defs.h` so callers can allocate and fill `struct cc_hw_desc` sequences.
- Risks: interface is intentionally low-level; callers must manage descriptor correctness, request lifetime, and callback semantics themselves.

## `sources/bpf-next/drivers/crypto/ccree/cc_sram_mgr.c`
- Purpose: tiny SRAM allocator plus helper to build descriptor sequences that write constants into device SRAM.
- Important symbols: `cc_sram_mgr_init()` sets the initial free offset, using `HOST_SEP_SRAM_THRESHOLD` on older hardware and zero on newer revisions. `cc_sram_alloc()` is a bump allocator with 4-byte alignment checks. `cc_set_sram_desc()` emits BYPASS descriptors that write 32-bit constants into SRAM.
- Integration role: `cc_hash_alloc()` uses this allocator to reserve space for digest-length and larval-digest constants, then `cc_init_hash_sram()` uses `cc_set_sram_desc()` + `send_request_init()` to populate SRAM.
- Dependencies: relies on register helpers, `cc_hw_desc` helpers, and driver-maintained `sram_free_offset`.
- Risks: allocator is monotonic and has no free path; correctness depends on one-time startup sizing. The SRAM size limit is global and fixed elsewhere.
- Study notes: the older-hardware threshold read explains why SRAM layout logic is revision-sensitive.

## `sources/bpf-next/drivers/crypto/ccree/cc_sram_mgr.h`
- Purpose: SRAM manager declarations and constants.
- Important symbols: `CC_CC_SRAM_SIZE` defaulting to 4096 bytes, `NULL_SRAM_ADDR`, and the public APIs `cc_sram_mgr_init()`, `cc_sram_alloc()`, and `cc_set_sram_desc()`.
- Integration role: shared interface for any code that needs stable device SRAM offsets or constant-write descriptors; in this subset, hashing is the main consumer.
- Risks: default SRAM size is compile-time and generic; if a platform’s real SRAM differs, callers depend on other code to override `CC_CC_SRAM_SIZE`.
- Study notes: `NULL_SRAM_ADDR` is `((u32)-1)`, so callers must treat it as an invalid offset, not a pointer.

## `sources/bpf-next/drivers/crypto/chelsio/Kconfig`
- Purpose: build-time configuration entry for the Chelsio crypto coprocessor driver.
- Important symbols/configuration: `CONFIG_CRYPTO_DEV_CHELSIO` is a tristate gated on `CHELSIO_T4`; it selects AES, GF128MUL, SHA1, SHA256, SHA512 library helpers plus `CRYPTO_AUTHENC`.
- Integration role: this exposes the driver in kernel config and ensures the required crypto helper libraries are linked when enabled.
- Risks: dependency is coarse-grained on the CXGB4 adapter family; there is no finer feature gating in this file.
- Study notes: help text states the built module name is `chcr`, which matches the Makefile.

## `sources/bpf-next/drivers/crypto/chelsio/Makefile`
- Purpose: object list and include-path wiring for the Chelsio crypto driver build.
- Important symbols/configuration: `ccflags-y := -I $(srctree)/drivers/net/ethernet/chelsio/cxgb4` adds access to CXGB4 headers. `obj-$(CONFIG_CRYPTO_DEV_CHELSIO) += chcr.o` builds the composite module from `chcr_core.o` and `chcr_algo.o`.
- Integration role: ties the crypto driver to the network driver’s header surface and names the final module object.
- Risks: the explicit include path shows a direct source dependency on the CXGB4 tree; header layout changes there can break this driver’s build.
- Study notes: no conditional object split is present here; all feature selection is pushed up into Kconfig and the source files themselves.
