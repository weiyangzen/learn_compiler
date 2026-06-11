## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport.c`
Implements the QAT ring transport layer: ring/bank allocation, DMA-backed ring setup, request enqueue (`adf_send_message`), response draining (`adf_handle_response`), interrupt enable/disable, bank initialization, and global transport lifetime (`adf_init_etr_data`/`adf_cleanup_etr_data`). It depends on hardware CSR ops from `adf_accel_devices.h`, config lookup via `adf_cfg_get_param_value`, ring sizing macros from `adf_transport_access_macros.h`, and debugfs hooks from `adf_transport_internal.h`.

Key symbols and risks: `adf_verify_ring_size`, `ADF_MAX_INFLIGHTS`, `adf_modulo`, `adf_reserve_ring`, `adf_response_handler`, shared `inflights` between TX/RX pairs, and config-driven ring selection. Notable study points are the 0x7F empty signature protocol, threshold-based backpressure (`adf_ring_nearly_full`), TX vs RX ring config split, and a likely cleanup bug: `adf_cleanup_etr_data()` frees `etr_data->banks->rings` after `cleanup_bank()` already freed each bank’s rings, suggesting double-free/invalid free potential.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport.h`
Public API for the transport layer used by higher crypto/compression code. It exposes opaque `adf_etr_ring_data`, callback type `adf_callback_fn`, and the main operations `adf_create_ring`, `adf_ring_nearly_full`, `adf_send_message`, and `adf_remove_ring`.

Integration role is narrow but central: algorithm code only needs this header to submit firmware messages without knowing bank/ring internals. Study note: `adf_create_ring` takes `num_mgs` in the prototype while the implementation uses `num_msgs`; harmless ABI-wise in C, but a small naming inconsistency.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport_access_macros.h`
Defines transport/ring constants and bit/size conversion macros: ring size encodings, message size encodings, minimum allocation size, modulo encoding, ring config builders, and inflight capacity calculations. This header is effectively the transport ABI contract between software ring bookkeeping and CSR programming.

Important symbols are `ADF_SIZE_TO_RING_SIZE_IN_BYTES`, `ADF_MSG_SIZE_TO_BYTES`, `ADF_MAX_INFLIGHTS`, `BUILD_RING_CONFIG`, `BUILD_RESP_RING_CONFIG`, and `ADF_RING_EMPTY_SIG`. Risks/study notes: many formulas assume power-of-two hardware encodings; `ADF_RING_SIZE_IN_BYTES_TO_SIZE` looks suspiciously asymmetric with `ADF_SIZE_TO_RING_SIZE_IN_BYTES` and is worth verifying where used.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport_debug.c`
Implements debugfs/seq_file views for rings and banks. Ring views dump configuration plus raw ring contents; bank views summarize active ring head/tail/empty state. It depends on `adf_transport_internal.h` structures and CSR accessor ops.

Key integration points are `adf_ring_debugfs_add/rm` and `adf_bank_debugfs_add/rm`, which are called from transport setup/teardown. Risks/study notes: debugfs creation errors are not fully checked beyond allocation, and `adf_bank_show` computes `ring_id = *((int *)v) - 1`, so seq iteration semantics deserve scrutiny when reasoning about off-by-one behavior.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport_internal.h`
Defines the private transport data model: `adf_etr_ring_data`, `adf_etr_bank_data`, `adf_etr_data`, and debugfs entry structs. It also provides debugfs stubs under `!CONFIG_DEBUG_FS`.

This header is the glue between transport core, debug code, and IRQ handlers. Study notes: `inflights` is a pointer shared between TX and matching RX rings, `head`/`tail` are 16-bit, and lock granularity is split between ring-local and bank-wide spinlocks.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_vf_isr.c`
Handles VF-side interrupts: MSI allocation, IRQ request, PF→VF message handling, bundle/ring interrupt bottom halves, and asynchronous VF stop/restart coordination via a workqueue. It depends on transport internals for bank 0 response handling and on PF/VF messaging helpers.

Important symbols are `adf_isr`, `adf_pf2vf_bh_handler`, `adf_pf2vf_handle_pf_restarting`, `adf_vf_isr_resource_alloc/free`, and the global `adf_vf_stop_wq`. Risks/study notes: only bank 0 gets a response tasklet here, so VF transport assumptions are fixed; interrupt masking/unmasking order is critical to avoid rescheduling storms.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw.h`
Base firmware ABI header shared by crypto, compression, admin, and PKE requests. It defines common request/response headers, generic mid-section fields, common flag setters/getters, response status extraction, and slice IDs.

This is foundational integration surface for all QAT firmware-facing code. Study notes: `QAT_FIELD_SET/GET` macros underpin most bitfield builders, request/response sizes are hardware ABI sensitive, and all struct layout assumptions are effectively wire format constraints.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_comp.h`
Compression firmware ABI: command IDs, session/request flags, request/response structs, state structs, CRC data layout, and RAM-bank configuration helpers. It extends `icp_qat_fw.h` for compression and decompression services.

Important symbols include `struct icp_qat_fw_comp_req`, `ICP_QAT_FW_COMP_FLAGS_BUILD`, `ICP_QAT_FW_COMP_REQ_PARAM_FLAGS_BUILD`, and `struct icp_qat_fw_comp_resp`. Study notes: this file is heavily bitfield-driven and doubles as hardware protocol documentation; incorrect flag packing or size assumptions would break firmware interoperability.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_init_admin.h`
Defines the admin/init firmware request/response ABI: init AE, heartbeat, capabilities, rate limiting, PM state, SVN operations, and various query responses. It is used for control-plane messaging rather than data-path crypto operations.

Key items are `enum icp_qat_fw_init_admin_cmd_id`, `struct icp_qat_fw_init_admin_req`, `struct icp_qat_fw_init_admin_resp`, and `struct icp_qat_fw_init_admin_pm_info`. Study notes: many responses multiplex different payloads through unions, so correct command/response pairing is essential.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_la.h`
Lookaside crypto firmware ABI for cipher/auth/authenc-style operations. It defines LA command IDs, service-specific flags, cipher/auth content descriptor control headers, request parameter structs, and LA response layout.

Integration role is direct: `qat_algs.c` builds `icp_qat_fw_la_bulk_req` and configures these fields to drive AES/HMAC operations. Risks/study notes: content descriptor offsets are in 8-byte units, slice chaining is encoded through `next_curr_id`, and the flag space mixes protocol, partial-operation, IV format, and state-update semantics.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_loader_handle.h`
Declares firmware loader state structures: AE state tracking, chip-specific loader metadata, MMIO base pointers, and DRAM descriptors. It is not executable logic itself but defines the in-memory control plane for microcode loading/authentication code elsewhere.

Important structs are `icp_qat_fw_loader_hal_handle`, `icp_qat_fw_loader_chip_info`, `icp_qat_fw_loader_handle`, and `icp_firml_dram_desc`. Study note: these structs mix hardware inventory, feature flags, and mapped CSR bases, so field correctness matters for loader portability across QAT generations.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_pke.h`
Public key engine firmware ABI. It defines PKE request/response headers, request body layout, and helper macros for validity and response status extraction.

This header is consumed directly by `qat_asym_algs.c` to submit RSA/DH operations. Study notes: unlike LA/compression requests, PKE messages are flatter and function ID driven; `func_id` selection is therefore a major correctness point in higher layers.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hal.h`
Hardware abstraction definitions for firmware loader and AE control: global CSR offsets, AE-local CSR offsets, FCU CSR offsets, bit positions, address translation macros, and MMIO helper macros over `ADF_CSR_RD/WR`.

Its integration role is low-level bring-up and firmware loading. Study notes: this file is effectively register-map documentation; mistakes here are catastrophic because nearly every macro writes raw MMIO without runtime validation.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw.h`
Core hardware crypto/compression configuration header. It defines cipher/auth/compression enums, capability bitmasks, config-word builders, algorithm-specific state sizes, and content descriptor layout helpers.

`qat_algs.c` and compression code rely on this file to build hardware content descriptors, so it sits between Linux crypto semantics and firmware ABI fields. Risks/study notes: duplicated AES XTS key-size macros appear in the file, and many config builders depend on exact bit encodings across generations.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_20_comp.h`
Generation-2.0 compression/decompression CSR builder helpers. It provides typed config structs and inline builders that pack fields using definitions from `icp_qat_hw_20_comp_defs.h`, then `swab32()` the result for hardware layout.

Integration is as a convenience layer for constructing compression CSR words elsewhere. Study note: the explicit byte-swap is generation-specific and easy to miss when comparing with later `51` builders that do not swap.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_20_comp_defs.h`
Enumerates bit positions, masks, defaults, and enums for QAT 2.0 compression/decompression CSR fields. It is purely definitional but essential to keep the builder helpers readable and type-safe.

Important content includes search depth, format, HBS/LBMS, token fusion, EDMM, and decompression speculative decoder controls. Study notes: default-value macros are abundant and likely intended for higher-level presets; this file is effectively hardware spec transcription.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_51_comp.h`
Generation-5.1 compression/decompression CSR builder helpers. It mirrors the 2.0 helper style with typed config structs and inline packing functions, but without `swab32()` and with newer field definitions.

Its role is to adapt software configuration to the 5.1 hardware register format. Study note: only a subset of available 5.1 fields are wrapped into helper structs here; callers needing SOM/skip-hash/bypass/ZSTD-frame knobs would need additional handling.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_hw_51_comp_defs.h`
Defines 5.1 compression/decompression CSR bitfields, enums, and defaults. Compared with the 2.0 defs, this version exposes more ZSTD- and internal-control-related fields and uses `GENMASK()`-style masks.

Integration role is the same as the 2.0 defs header. Risks/study notes: some enums share values or look redundant, e.g. `LEVEL_9` and `LEVEL_10` both map to `0x4`, so consumers should not assume semantic uniqueness from enum names alone.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_uclo.h`
Large firmware object/UCLO format header covering UOF/SUOF/MOF container metadata, AE modes, init memory/register records, signed image/auth headers, and loader-related constants. It is the schema backing firmware image parsing and authentication.

This file’s integration role is binary-tooling and firmware-loader ABI rather than datapath execution. Study notes: many structs are serialized file-format overlays; field ordering and sizing are externally constrained and should be treated as binary ABI.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs.c`
Implements symmetric crypto algorithm registration and request construction for QAT-backed Linux crypto API operations: AEAD `authenc(hmac(sha1|sha256|sha512),cbc(aes))` plus skcipher `cbc(aes)`, `ctr(aes)`, and `xts(aes)`. It builds content descriptors and firmware requests, manages per-tfm DMA state, updates IVs, and routes completions via `qat_alg_callback`.

Important symbols are `qat_alg_aead_init_enc_session`, `qat_alg_aead_init_dec_session`, `qat_alg_skcipher_init_com`, `qat_alg_xts_reverse_key`, and the callback/update-IV path. Risks/study notes: per-key DMA allocations are long-lived tfm state, AES-XTS 192-bit halves fall back to software, AES-V2 capability changes UCS-slice handling, and several offset calculations rely on exact packed descriptor layout.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs_send.c`
Shared message-submission and backlog logic for symmetric/asymmetric/compression algorithms. It offers retry-based sending for non-backlog requests and queue-based deferred sending when `CRYPTO_TFM_REQ_MAY_BACKLOG` is set.

Key functions are `qat_alg_send_message_retry`, `qat_alg_send_backlog`, `qat_alg_try_enqueue`, and `qat_alg_send_message_maybacklog`. Study notes: it uses transport-level `adf_ring_nearly_full` heuristics before enqueue, and backlog fairness is simple FIFO with no admission control beyond ring availability.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs_send.h`
Declares the generic backlog and request wrapper structures used by all algorithm families. `qat_instance_backlog` holds a spinlocked pending list; `qat_alg_req` stores the firmware request pointer, destination ring, crypto async request, and backlog owner.

Its role is cross-cutting infrastructure for async submission. Study note: it includes `adf_transport_internal.h`, so higher layers gain direct dependency on private transport types rather than only the public transport API.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_asym_algs.c`
Implements QAT-backed asymmetric algorithms for the Linux crypto API: RSA (`akcipher`) and DH (`kpp`). It encodes QAT PKE requests, allocates/alines/maps input/output buffers, chooses firmware function IDs by modulus size, handles software fallback for unsupported DH parameter sizes, and completes requests from `qat_alg_asym_callback`.

Important areas are RSA key material DMA ownership in `qat_rsa_ctx`, CRT-mode setup in `qat_rsa_setkey_crt`, DH function-ID selection, and request buffer alignment/copying for non-contiguous scatterlists. Risks/study notes: function coverage is size-limited and hard-coded, private key components are manually zeroed/freed, and correctness hinges on exact padding/left-alignment into modulus-sized buffers.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_bl.c`
Builds and frees QAT buffer-list descriptors from Linux scatterlists. It maps source/destination segments for DMA, supports skip offsets and optional extra destination buffers, and uses fixed in-request storage when the SG count is small.

This file is a core data-path dependency for symmetric and compression requests. Risks/study notes: `sg_virt()` assumptions mean callers need virtually addressable SG entries, DMA direction differs for in-place vs out-of-place operations, and cleanup paths are intricate because they unwind partially mapped descriptor arrays.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_bl.h`
Declares QAT buffer-list wire/layout structs and request buffer bookkeeping. It also provides `qat_algs_alloc_flags()` to map async-request sleepability to `GFP_KERNEL` vs `GFP_ATOMIC`.

Important symbols are `qat_alg_buf`, `qat_alg_buf_list`, `qat_alg_fixed_buf_list`, `qat_request_buffs`, and `qat_sgl_to_bufl_params`. Study note: the `static_assert` protects the packed header/layout contract, which matters because these descriptors are DMAed to hardware.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_algs.c`
Implements asynchronous compression algorithm registration and request handling for deflate and ZSTD-related modes. It builds compression/decompression requests, submits them through QAT rings, handles completions, provides ZSTD/LZ4S hybrid processing, and manages fallback to software `zstd` when hardware limits are exceeded.

Important areas are `qat_comp_generic_callback`, `qat_comp_alg_compress_decompress`, the per-stream ZSTD scratch allocator, and the dual registration model (`qat_acomp_zstd_lz4s` vs `qat_acomp_zstd_native`). Risks/study notes: produced-size/overflow handling is subtle, the LZ4S-to-ZSTD path depends on temporary buffers and sequence decoding, and algorithm exposure depends on capability bits `ADF_ACCEL_CAPABILITIES_EXT_ZSTD_LZ4S` and `ADF_ACCEL_CAPABILITIES_EXT_ZSTD`.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_req.h`
Small helper header for building compression firmware requests from prebuilt context templates and for decoding completion fields. It abstracts request copying, source/destination population, opaque tagging, and response counter/error/status extraction.

Its integration role is convenience and consistency for `qat_comp_algs.c`. Study note: decompression uses the second template slot in the context buffer (`fw_tmpl++`), so `QAT_COMP_CTX_SIZE` intentionally holds back-to-back comp/decomp request skeletons.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_zstd_utils.c`
Implements `qat_alg_dec_lz4s`, a decoder that turns QAT LZ4S-style output into `ZSTD_Sequence` plus literals, inserting explicit block delimiters to keep decompressed block sizes within `ZSTD_BLOCKSIZE_MAX`. It is used by the compression completion path to synthesize ZSTD output from LZ4S hardware results.

Important symbols are `emit_delimiter`, `QAT_ZSTD_BLOCK_MAX`, `QAT_ZSTD_LIT_COPY_LEN`, and the token parsing logic. Risks/study notes: the parser assumes valid LZ4S framing from hardware, sequence-capacity overflow is explicitly guarded, and literal copying uses fixed 8-byte chunks past logical ends, relying on scratch buffer slack rather than byte-precise bounds.

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_zstd_utils.h`
Header for the LZ4S-to-ZSTD conversion helper. It exports `qat_alg_dec_lz4s` and the literal-copy chunk size constant used by the implementation and callers.

Integration role is narrow but important for the ZSTD hybrid path in `qat_comp_algs.c`. Study note: it includes `linux/zstd_lib.h`, so the helper is coupled to kernel ZSTD sequence APIs rather than a QAT-local abstraction.
