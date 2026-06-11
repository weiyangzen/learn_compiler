## `sources/bpf-next/drivers/crypto/ccree/cc_aead.c`
- Purpose: implements CryptoCell AEAD support for the Linux crypto API, covering authenc(HMAC-SHA1/SHA256 + AES/3DES), XCBC-based authenc, CCM, RFC4309 CCM, GCM, RFC4106 GCM, and RFC4543 GMAC-style processing.
- Important symbols: `struct cc_aead_ctx` holds per-tfm keying/mode state and DMA-backed key material; `struct cc_aead_handle` owns per-driver AEAD registration state and SRAM workspace; `cc_aead_init()/cc_aead_exit()` allocate/free coherent key/auth buffers; `cc_aead_setkey()` splits authenc keys via `crypto_authenc_extractkeys()` and prepares HMAC/XCBC hardware state.
- Descriptor builders: `hmac_setkey()`, `xcbc_setkey()`, `cc_set_cipher_desc()`, `cc_set_hmac_desc()`, `cc_set_xcbc_desc()`, `cc_ccm()`, `cc_gcm()` assemble hardware sequences; `cc_proc_aead()` is the main request path and chooses single-pass vs double-pass based on `validate_data_size()`.
- Dependencies: tightly coupled to `cc_buffer_mgr` for request mapping/unmapping, `cc_request_mgr` for submission, `cc_hash` for larval digest/digest-length SRAM state, and `cc_sram_mgr` for scratch SRAM.
- Integration role: `cc_aead_alloc()` registers the AEAD algorithm table during driver probe, filtered by hardware revision and standards body; completion comes back through `cc_aead_complete()`, which restores IVs and verifies tags on decrypt.
- Risks/study notes: request behavior depends heavily on `aead_req_ctx` fields prepared by the buffer manager; decrypt failure zeroes plaintext with `sg_zero_buffer()` before returning `-EBADMSG`; RFC4309/RFC4106/RFC4543 wrappers rewrite IV/AAD semantics in-place; tag-copy logic for fragmented ICVs depends on `cc_copy_sg_portion()` offset semantics and is worth verifying carefully.

## `sources/bpf-next/drivers/crypto/ccree/cc_aead.h`
- Purpose: defines AEAD request-local state and constants shared between AEAD core logic and the buffer manager.
- Important symbols: `struct aead_req_ctx` carries MAC scratch buffers, synthesized IVs, GCM/CCM helper buffers, DMA addresses, SG/MLLI metadata, mode flags, and operation mode (`plaintext_authenticate_only` for RFC4543).
- Configuration constants: CCM offsets (`CCM_B0_OFFSET`, `CCM_A0_OFFSET`, `CCM_CTR_COUNT_0_OFFSET`), RFC4106/RFC4543 IV layout constants, `MAX_MAC_SIZE`, and `CCM_CONFIG_BUF_SIZE` are hardware-facing layout definitions.
- Dependencies: pulls in Linux crypto headers plus `async_gen_req_ctx`, `cc_mlli`, and DMA buffer typing from other driver headers.
- Integration role: this is the shared contract between `cc_aead.c` descriptor setup and `cc_buffer_mgr.c` mapping/unmapping.
- Risks/study notes: this struct is large and stateful, so the explicit `memset()` in encrypt/decrypt entry points is important; several fields are cacheline-aligned to avoid HW/CPU coherence issues; `ccm_header_size_null = -1` is a sentinel used to distinguish “not CCM” from “zero-length AAD”.

## `sources/bpf-next/drivers/crypto/ccree/cc_buffer_mgr.c`
- Purpose: central DMA/scatterlist/MLLI handling for cipher, AEAD, and hash requests.
- Important symbols: `struct buffer_array` is a transient plan for building MLLI tables; `cc_map_cipher_request()`, `cc_map_aead_request()`, `cc_map_hash_request_update()/final()` map SGs and auxiliary buffers; `cc_unmap_*()` free the mappings and DMA pool allocations.
- Descriptor-prep support: `cc_generate_mlli()` builds HW link tables from SGs, `cc_aead_chain_assoc()/iv()/data()` split AEAD input into assoc/data/IV views, and `cc_prepare_aead_data_*()` computes where the ICV lives for contiguous vs fragmented tails.
- Dependencies: Linux DMA/scatterwalk helpers, `cc_lli_defs` for LLI formatting, and request-context definitions from cipher/hash/AEAD headers.
- Integration role: all execution paths in `cc_cipher.c` and `cc_aead.c` depend on this file to convert Linux SG requests into DLLI/MLLI buffers the descriptor engine can consume.
- Risks/study notes: in-place vs out-of-place and single-pass vs double-pass AEAD paths are subtle and easy to regress; fragmented-tag handling copies MAC bytes into temporary buffers on some paths; `cc_copy_sg_portion()` uses inclusive-looking length math (`end - to_skip + 1`), so callers passing `start, start + len` deserve careful review.

## `sources/bpf-next/drivers/crypto/ccree/cc_buffer_mgr.h`
- Purpose: exposes buffer/DMA abstractions and request-mapping APIs used by cipher, hash, and AEAD code.
- Important symbols: `enum cc_req_dma_buf_type` distinguishes no buffer/DLLI/MLLI; `struct cc_mlli` stores SRAM address plus SG/MLLI counts; `struct mlli_params` owns DMA-pool allocated MLLI memory.
- Integration role: forms the interface between algorithm code and SG/DMA plumbing, especially `cc_map_aead_request()` and `cc_map_cipher_request()`.
- Dependencies: depends on `cc_driver.h` for driver context and common types.
- Risks/study notes: callers must maintain strict map/unmap symmetry and populate the matching request-context layout expected by these APIs.

## `sources/bpf-next/drivers/crypto/ccree/cc_cipher.c`
- Purpose: implements symmetric cipher support for CryptoCell skcipher algorithms, including AES, DES/3DES, SM4, XTS, CBC-CTS, CTR, OFB-like state handling, ESSIV, and protected-key variants.
- Important symbols: `struct cc_cipher_ctx` tracks mode, key type, DMA-mapped user key, protected-key metadata, and ESSIV fallback state; `cc_cipher_setkey()` handles normal keys, `cc_cipher_sethkey()` parses protected-key tokens, and `cc_cipher_process()` is the main per-request execution path.
- Descriptor builders: `cc_setup_state_desc()`, `cc_setup_key_desc()`, `cc_setup_xex_state_desc()`, `cc_setup_flow_desc()`, and `cc_setup_readiv_desc()` program the hardware pipeline; `cc_cipher_complete()` restores IV state and unmaps resources.
- Dependencies: `cc_buffer_mgr` for DMA/MLLI setup, `cc_request_mgr` for queueing, Linux crypto helpers for DES/XTS validation, and software `sha256`/fallback skcipher for ESSIV.
- Integration role: `cc_cipher_alloc()` registers the algorithm table during probe, filtered by hardware revision, security-disable state, and standards body support.
- Risks/study notes: ESSIV only runs natively for 256-bit AES and otherwise depends on an optional fallback tfm; protected keys are mode- and hardware-revision-restricted; CPP keys bypass some normal IV readback behavior; key-buffer sizing and DMA sync are mode-dependent, especially for ESSIV’s doubled key material.

## `sources/bpf-next/drivers/crypto/ccree/cc_cipher.h`
- Purpose: declares skcipher request context and the protected-key token ABI.
- Important symbols: `struct cipher_req_ctx` stores async metadata, DMA buffer mode, MLLI counts, copied IV, and MLLI allocation state; `struct cc_hkey_info` is the packed token consumed by `cc_cipher_sethkey()`.
- Integration role: shared between `cc_cipher.c` and `cc_buffer_mgr.c` for request setup/unmap.
- Risks/study notes: `CC_HW_KEY_SIZE` is ABI-relevant because protected-key requests must match this exact packed structure layout.

## `sources/bpf-next/drivers/crypto/ccree/cc_crypto_ctx.h`
- Purpose: defines hardware-facing crypto sizes, block lengths, key lengths, and driver enums for engines, algorithms, modes, and directions.
- Important symbols: `enum drv_cipher_mode`, `enum drv_hash_mode`, `enum drv_hash_hw_mode`, and the AES/DES/SHA size macros are the canonical vocabulary used across descriptor programming.
- Dependencies: this header is effectively foundational; most other source files include it directly or via `cc_driver.h`.
- Integration role: keeps software and hardware descriptor fields aligned on the same numeric mode values.
- Risks/study notes: enum numeric values appear ABI-sensitive to the hardware programming model, so renumbering or “cleanup” refactors would be dangerous.

## `sources/bpf-next/drivers/crypto/ccree/cc_debugfs.c`
- Purpose: provides debugfs visibility into CryptoCell registers and a few runtime properties.
- Important symbols: global `cc_debugfs_dir`, per-device `regs` and `version` regsets, and `cc_debugfs_init()/fini()` for lifecycle.
- Dependencies: Linux `debugfs`, register offsets/macros from `cc_driver.h`, and hardware revision fields from `cc_drvdata`.
- Integration role: initialized during probe after basic register setup, giving operators a lightweight inspection surface without affecting crypto execution paths.
- Risks/study notes: version register selection changes across hardware revisions; failure to allocate the secondary version regset is intentionally non-fatal; the root debugfs directory is global, while device subdirs are per-instance.

## `sources/bpf-next/drivers/crypto/ccree/cc_debugfs.h`
- Purpose: compile-time wrapper around the debugfs support.
- Important symbols: real prototypes under `CONFIG_DEBUG_FS`, no-op inline stubs otherwise.
- Integration role: lets the main driver call debugfs setup/teardown unconditionally.
- Risks/study notes: minimal logic here; the `#endif` comment says `CC_SYSFS` rather than `CC_DEBUGFS`, which is cosmetic but mildly confusing.

## `sources/bpf-next/drivers/crypto/ccree/cc_driver.c`
- Purpose: top-level platform driver for ARM CryptoCell REE, responsible for hardware identification, resource setup, PM/clocking, IRQ handling, subsystem init order, and teardown.
- Important symbols: `struct cc_hw_data` hardware-match table, `init_cc_resources()` probe-time bring-up, `cc_isr()` interrupt handler, `init_cc_regs()/fini_cc_regs()`, and `cc_get_default_hash_len()`.
- Dependencies: platform/OF/PM/clock infrastructure plus all driver submodules (`request_mgr`, `buffer_mgr`, `hash`, `cipher`, `aead`, `sram_mgr`, `debugfs`, `fips`).
- Integration role: this is the orchestration point; probe allocates `cc_drvdata`, validates hardware identity, configures cache/shareability policy, initializes managers, then registers crypto algorithms.
- Configuration: module params `dump_desc`, `dump_bytes`, and `sec_disable` change logging and security-function exposure; algorithm registration is also gated by `std_bodies` and hardware revision.
- Risks/study notes: bring-up/teardown order is coupled across subsystems and must stay mirrored; interrupt masking differs across hardware generations; security-disabled mode changes both available algorithms and completion-mask behavior; `pm_runtime_get_sync()` error handling is careful but central to probe correctness.

## `sources/bpf-next/drivers/crypto/ccree/cc_driver.h`
- Purpose: shared driver-wide definitions for hardware revisioning, algorithm templates, request wrappers, register helpers, and the main `cc_drvdata`.
- Important symbols: `struct cc_drvdata`, `struct cc_crypto_alg`, `struct cc_alg_template`, `struct cc_crypto_req`, `struct async_gen_req_ctx`, and helpers like `drvdata_to_dev()`, `cc_ioread()/cc_iowrite()`, `cc_gfp_flags()`.
- Configuration constants: hardware revision enums, standards-body flags, interrupt masks, `MAX_MLLI_BUFF_SIZE`, `CC_CRA_PRIO`, DMA mask length, and conditional `set_queue_last_ind()`.
- Integration role: every major source file in this subset depends on this header for common state and hardware utility functions.
- Risks/study notes: several constants are hardware-capacity assumptions rather than generic limits; `set_queue_last_ind()` silently becomes a no-op on older revisions, so descriptor behavior is generation-sensitive.

## `sources/bpf-next/drivers/crypto/ccree/cc_fips.c`
- Purpose: manages REE/TEE FIPS status synchronization and handles TEE-reported crypto errors via interrupt-deferred tasklet work.
- Important symbols: `struct cc_fips_handle`, `cc_get_tee_fips_status()`, `cc_set_ree_fips_status()`, notifier callback `cc_ree_fips_failure()`, tasklet `fips_dsr()`, and `cc_fips_init()/fini()`.
- Dependencies: Linux FIPS notifier chain, tasklets, `fips_enabled`, and MMIO helpers from `cc_driver.h`.
- Integration role: initialized during probe on newer hardware, triggered by `cc_isr()` when the GPR0 interrupt fires, and used at the end of probe to report REE self-test success to the TEE.
- Risks/study notes: `tee_fips_error()` can panic the kernel when `fips_enabled` is set; the visible `fips_dsr()` unmask path appears suspicious because it uses `CC_REG(HOST_IMR)` directly instead of reading the register value before masking/unmasking, which is worth validating.

## `sources/bpf-next/drivers/crypto/ccree/cc_fips.h`
- Purpose: config-gated public interface for the FIPS support.
- Important symbols: `enum cc_fips_status` bit values shared with TEE/REE signaling and the exported init/fini/handler/status functions.
- Integration role: allows the main driver and ISR path to call into FIPS support when `CONFIG_CRYPTO_FIPS` is enabled, while compiling to no-ops otherwise.
- Risks/study notes: these enum values are protocol bits written into `HOST_GPR0`/read from `GPR_HOST`, so they are externally significant beyond normal internal enums.
