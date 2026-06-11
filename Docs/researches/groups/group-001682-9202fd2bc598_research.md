## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_workarounds.c`
- Purpose/integration: GT selftests for i915 workaround programming and engine whitelist behavior. `intel_workarounds_live_selftests()` registers checks for dirty whitelist writes, reset persistence, per-context isolation, and WA list verification across GPU/engine reset paths.
- Key symbols/deps/risks: request helpers (`request_add_sync()`, `request_add_spin()`), whitelist readers/writers (`read_nonprivs()`, `check_whitelist()`, `check_dirty_whitelist()`), reset probes (`check_whitelist_across_reset()`), and WA snapshot/verify helpers (`reference_lists_*()`, `verify_wa_lists()`). Heavily depends on selftest scaffolding, MI command emission, spinner requests, GGTT scratch/batch VMAs, and runtime PM; failures can wedge the GT or turn timeouts into `-EIO`, and several platform quirks are hard-coded (`wo_registers`, pardon/write-only exceptions).

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftests/mock_timeline.c`
- Purpose/integration: Minimal selftest initializer/finalizer for `struct intel_timeline`, avoiding full GT setup.
- Key symbols/deps/risks: `mock_timeline_init()` seeds mutexes, active-fence state, request lists, and syncmap with `gt = NULL`; `mock_timeline_fini()` only frees the syncmap. Safe for unit-style tests, but intentionally incomplete for production use because it does not wire a real GT or lifecycle beyond basic container state.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftests/mock_timeline.h`
- Purpose/integration: Tiny public header exposing the mock timeline helpers to selftests.
- Key symbols/deps/risks: Forward-declares `struct intel_timeline` and exports `mock_timeline_init()` / `mock_timeline_fini()`. No policy here; it just marks the mock API boundary.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/shaders/clear_kernel/hsw.asm`
- Purpose/integration: Hand-written Haswell shader kernel used for PAVP buffer clear: it zeroes render-target blocks and scrubs all GRF registers with a caller-supplied word, with optional instrumentation and programmable delay.
- Key symbols/deps/risks: Curbe comments define ABI for offsets, clear word, delay, instrumentation enable, and topology counts; BTI 0/1 define render target vs instrumentation surface layout. The code reads `sr0` to derive slice/HSID/EU/thread slot, updates an instrumentation histogram via media block read/write, emits two 16x16 zero writes, then loops across GRFs; it is highly ISA/platform specific, so branch offsets, message descriptors, and register semantics are brittle ABI.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/shaders/clear_kernel/ivb.asm`
- Purpose/integration: Ivy Bridge variant of the same PAVP clear kernel, preserving the same curbe and binding-table contract while using IVB-specific control-flow offsets.
- Key symbols/deps/risks: The overall flow matches the HSW kernel: optional instrumentation, delay loop, dual media block clear, then GRF scrubbing and EOT. Study it as a platform fork rather than a different algorithm; the main risk is silent divergence between nearly duplicated assembly sources.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/shmem_utils.c`
- Purpose/integration: Shared-memory helpers for creating anonymous shmem files from raw data or GEM objects and for reading/writing/mapping them page-by-page.
- Key symbols/deps/risks: `shmem_create_from_data()`, `shmem_create_from_object()`, `shmem_pin_map()`, `shmem_unpin_map()`, `shmem_read_to_iosys_map()`, `shmem_read()`, and `shmem_write()` bridge shmem, GEM objects, and `iosys_map`. The implementation depends on shmem page lookup, `vmap()`, local kmap, and GEM CPU mappings; callers must handle `NULL` from `shmem_pin_map()` instead of `ERR_PTR`, and large-object copies/mappings are eager rather than streaming.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/shmem_utils.h`
- Purpose/integration: Public declarations for the shmem utility layer used elsewhere in GT code and selftests.
- Key symbols/deps/risks: Defines the API surface for shmem creation, pin-mapping, and read/write helpers against `struct file`, `struct drm_i915_gem_object`, and `struct iosys_map`. The header is intentionally narrow; ownership and lifetime rules remain in the C implementation.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/st_shmem_utils.c`
- Purpose/integration: Selftest coverage for the shmem utility API.
- Key symbols/deps/risks: `igt_shmem_basic()` verifies create/read/write/map behavior with a single `u32`, and `shmem_utils_mock_selftests()` registers it as an i915 subtest. Coverage is intentionally shallow: it validates the happy path only, not multi-page offsets, large objects, or error handling.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/sysfs_engines.c`
- Purpose/integration: Builds `/sys/.../engine/<engine>/` nodes exposing engine identity, capabilities, and runtime scheduling/timeout tunables, plus a `.defaults` child with default values.
- Key symbols/deps/risks: Attribute handlers cover name/class/instance/MMIO/capabilities and writable knobs for busywait, timeslice, stop timeout, preempt timeout, and heartbeat; values are validated through `intel_clamp_*()` helpers and sometimes re-arm active timers. Integration is via `intel_engines_add_sysfs()`, and the main risks are partial-setup failure paths, sparse capability-name tables, and the unusual `goto`/`if (0)` error-label pattern that makes cleanup flow easy to misread.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/sysfs_engines.h`
- Purpose/integration: Export point for registering engine sysfs nodes.
- Key symbols/deps/risks: Declares `intel_engines_add_sysfs(struct drm_i915_private *i915)`. No policy lives here.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_actions_abi.h`
- Purpose/integration: ABI constants for GuC host actions, especially HXG/MMIO requests like `HOST2GUC_SELF_CFG` and `HOST2GUC_CONTROL_CTB`, plus older action/status enums still consumed by driver code.
- Key symbols/deps/risks: Important macros define message lengths and bitfields for KLV self-config and CTB enable/disable, while enums cover legacy action IDs, RC/preempt options, report status, sleep-state status, and TLB invalidation modes. This file is pure protocol contract: any mismatch with firmware semantics is a compatibility break.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_actions_slpc_abi.h`
- Purpose/integration: SLPC ABI layout and event definitions, including the shared data buffer layout, override parameter packing, task/global state enums, and the SLPC H2G request format.
- Key symbols/deps/risks: `struct slpc_shared_data`, `struct slpc_task_state_data`, `struct slpc_context_frequency_request`, and `struct slpc_optimized_strategies` define packed firmware-visible layouts; enums cover parameter IDs, media ratio modes, power profiles, and events. Visible study risk: `HOST2GUC_PC_SLPC_REQUEST_MSG_MAX_LEN` references `HOST2GUC_PC_SLPC_REQUEST_REQUEST_MSG_MIN_LEN`, which looks like a typo/undefined macro and is worth checking in build consumers.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_communication_ctb_abi.h`
- Purpose/integration: ABI for GuC CT buffer transport, including descriptor structure, generic CTB message header, and HXG-over-CTB framing.
- Key symbols/deps/risks: `struct guc_ct_buffer_desc` is fixed at 64 bytes via `static_assert`; macros define head/tail/status bits and header fields like fence, format, and payload length. This is foundational binary-tooling surface for CTB producers/consumers, so dword counts and ring semantics matter more than C logic.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_communication_mmio_abi.h`
- Purpose/integration: Describes the MMIO scratch-register transport used before CTB comes up and for a few setup commands.
- Key symbols/deps/risks: The single concrete constant is `GUC_MAX_MMIO_MSG_LEN = 4`, matching the small HXG payload capacity noted in comments. This file is mostly documentation glue tying MMIO transport to HXG message format.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_errors_abi.h`
- Purpose/integration: Enumerates GuC response codes and boot/load-status codes for firmware bring-up and failure reporting.
- Key symbols/deps/risks: `enum intel_guc_response_status`, `enum intel_guc_load_status`, and `enum intel_bootrom_load_status` provide named decode values for status registers and protocol failures. Driver logging and diagnostics depend on these staying aligned with firmware.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_klvs_abi.h`
- Purpose/integration: Defines generic GuC KLV packing and the currently known self-config, scheduling-policy, context-policy, and workaround KLV IDs.
- Key symbols/deps/risks: Important keys include H2G/G2H CTB addresses/sizes, per-context scheduling quantum/preemption/priority, and workaround KLVs like serialized RA mode. This file is protocol vocabulary rather than logic; correctness depends on callers supplying matching lengths and value formats.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_messages_abi.h`
- Purpose/integration: Core HXG message grammar for all GuC exchanges: generic header, request/event forms, busy/retry/failure/response formats, and deprecated legacy masks.
- Key symbols/deps/risks: The important contract is encoded in `GUC_HXG_MSG_*`, `GUC_HXG_REQUEST_MSG_*`, `GUC_HXG_RESPONSE_MSG_*`, and related type values. This header underpins MMIO, CTB, self-config, and proxy code, so bitfield drift would cascade across the whole GuC stack.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/guc_capture_fwif.h`
- Purpose/integration: Firmware-interface structs for GuC error capture registration, caching, and parsed output handling.
- Key symbols/deps/risks: Notable types are `__guc_capture_bufstate`, `__guc_capture_parsed_output`, `guc_debug_capture_list`, `guc_state_capture_t`, `guc_state_capture_group_t`, and `intel_guc_state_capture`. The design mixes packed firmware structs with driver-only cache/list bookkeeping; preallocation limits (`PREALLOC_NODES_MAX_COUNT`) and per-node MMIO sizing are explicit pressure points.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_binary_headers.h`
- Purpose/integration: Packed header definitions for parsing GSC firmware binaries: pointer layout, BPDT, CPD, and manifest records.
- Key symbols/deps/risks: `intel_gsc_layout_pointers`, `intel_gsc_bpdt_header/entry`, `intel_gsc_cpd_header_v2/entry`, and `intel_gsc_manifest_header` provide the offsets and masks consumed by GSC firmware parsing. This is binary-ABI material; alignment, masks, and signatures are the important study points.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_fw.c`
- Purpose/integration: Implements GSC firmware state queries, binary-version extraction, upload to dedicated stolen memory, hardware submission of the `GSC_FW_LOAD` command, wait-for-init, and compatibility-version query through HECI.
- Key symbols/deps/risks: `intel_gsc_fw_get_binary_info()` walks layout pointers -> BPDT -> CPD -> `RBEP.man` manifest; `intel_gsc_uc_fw_upload()` coordinates copy, FLR-on-fini setup, load submission, init wait, compatibility query, and firmware-status transitions. Visible risks include strict binary-layout assumptions, use of `strcmp()` on fixed-width CPD entry names, no obvious explicit error if the manifest entry is missing, and hard-coded ARL minimum-version gates.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_fw.h`
- Purpose/integration: Public interface for GSC firmware parsing/upload/status checks.
- Key symbols/deps/risks: Declares the upload path, binary-info parser, and proxy/fw-init status helpers. The header is small but central to GSC lifecycle orchestration in `intel_gsc_uc.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_proxy.c`
- Purpose/integration: Software proxy bridge between GSC and CSME using the Linux component framework plus the MEI GSC proxy interface; it services GSC proxy-init and later HECI2-triggered message relays.
- Key symbols/deps/risks: `proxy_query()` loops query/payload/end messages, `proxy_send_to_gsc()` and `proxy_send_to_csme()` move data across the GGTT-backed channel, and bind/unbind hooks enable or disable HECI2 IRQs. Correctness hinges on `intel_gsc_proxy_header` validation, bounded message sizes, and ordered worker/IRQ/component interaction; a bad proxy exchange can render GSC unusable after load.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_proxy.h`
- Purpose/integration: API surface for GSC proxy initialization, teardown, worker-side request handling, and IRQ entry.
- Key symbols/deps/risks: Exposes `intel_gsc_proxy_init()`, `intel_gsc_proxy_fini()`, `intel_gsc_proxy_request_handler()`, and `intel_gsc_proxy_irq_handler()`. The contract assumes an `intel_gsc_uc` owner with proxy state already embedded.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc.c`
- Purpose/integration: Top-level lifecycle manager for the GSC microcontroller: early init, full init, workqueue-driven load/proxy handling, resume-triggered deferred load, status printing, and resource teardown.
- Key symbols/deps/risks: `gsc_work()` serializes `GSC_ACTION_FW_LOAD` and `GSC_ACTION_SW_PROXY`, `gsc_allocate_and_map_vma()` reserves stolen memory for firmware use, and `intel_gsc_uc_load_start()` queues async load. Important integration points are pinned GSCCS context creation, best-effort proxy init (return value ignored), HuC auth sequencing, and status transitions; the code is intentionally asynchronous and sensitive to PM/IRQ ordering.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc.h`
- Purpose/integration: Data model for GSC state plus small inline capability checks.
- Key symbols/deps/risks: `struct intel_gsc_uc` embeds generic firmware state, release/security versions, stolen-memory VMA/iomap, GSCCS context, ordered workqueue actions, and proxy channel/component state. Study note: the struct makes clear that GSC “running” depends on both firmware upload and later proxy establishment; the header also declares `intel_gsc_uc_suspend()`, whose definition is not visible in the provided subset.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_debugfs.c`
- Purpose/integration: Registers a single GT debugfs file, `gsc_info`, that dumps GSC firmware/load state through `intel_gsc_uc_load_status()`.
- Key symbols/deps/risks: `gsc_info_show()` gates on `intel_gsc_uc_is_supported()` and uses the GT debugfs helper macro `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE`. Thin wrapper only; no state mutation.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_debugfs.h`
- Purpose/integration: Header for the GSC debugfs registration hook.
- Key symbols/deps/risks: Declares `intel_gsc_uc_debugfs_register()`. No logic.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_heci_cmd_submit.c`
- Purpose/integration: Submission helpers for privileged and non-privileged GSC HECI packets via the GSCCS engine, plus MTL header construction.
- Key symbols/deps/risks: `intel_gsc_uc_heci_cmd_submit_packet()` emits `GSC_HECI_CMD_PKT` directly in a request; `intel_gsc_uc_heci_cmd_submit_nonpriv()` emits the same packet into a caller-owned batch buffer under GEM WW locking; `intel_gsc_uc_heci_cmd_emit_mtl_header()` formats the transport header and special-cases PXP session bits. Risks are timeout-heavy behavior, reliance on request-start latency heuristics, and caller responsibility for valid VMA/command storage on the non-privileged path.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_heci_cmd_submit.h`
- Purpose/integration: Public declarations and packet/header structs for GSC HECI submission.
- Key symbols/deps/risks: Defines `struct intel_gsc_mtl_header`, HECI client IDs, session-handle flag bits, latency constant, and `struct intel_gsc_heci_non_priv_pkt`. Visible study note: `intel_gsc_uc_heci_cmd_emit_mtl_header()` is declared twice, which is harmless but redundant and easy to drift.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc.c`
- Purpose/integration: Core GuC manager covering early/late init, interrupt plumbing, parameter-block construction, MMIO command transport, HuC auth, suspend handling, GuC-visible memory allocation, self-config KLV submission, crash/event handling, and status dumping.
- Key symbols/deps/risks: Important paths include `intel_guc_init_*()`, `intel_guc_send_mmio()`, `intel_guc_allocate_vma()/intel_guc_allocate_and_map_vma()`, `intel_guc_self_cfg32/64()`, and `intel_guc_write_barrier()`. This file is the hub joining firmware, CT, ADS, capture, submission, SLPC, and PM state; the main risks are protocol timing/ordering, forcewake/IRQ correctness, and heavy platform-specific feature/WA gating.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc.h`
- Purpose/integration: Master GuC state structure and the inline control surface used throughout the i915 GT/uc stack.
- Key symbols/deps/risks: `struct intel_guc` embeds firmware/log/CT/SLPC/capture state, submission bookkeeping, send-register metadata, GGTT ADS allocations, timestamp tracking, and dead-GuC recovery worker state. The header shows the breadth of GuC coupling: scheduling, CT transport, TLB invalidation, error capture, and ADS all converge here, so field ownership and lock domains (`irq_lock`, `send_mutex`, `submission_state.lock`) are critical study points.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ads.c`
- Purpose/integration: Builds, lays out, initializes, resets, and tears down the GuC ADS blob, including policies, GT system info, engine-usage records, MMIO save/restore regsets, golden contexts, workaround KLVs, capture lists, and private data.
- Key symbols/deps/risks: Offset/size calculators (`guc_ads_*_offset/size()`), regset builders (`guc_mmio_reg_state_create/init()`), golden-context setup (`guc_prep_golden_context()`, `guc_init_golden_context()`), capture-list population, and WA-KLV generation are the core mechanisms. This is dense binary-layout code: page alignment, GGTT offsets, engine-class mapping, MCR steering, and duplicated init-vs-init_late phases are the major study areas and failure points.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ads.h`
- Purpose/integration: Exported ADS lifecycle and inspection helpers.
- Key symbols/deps/risks: Declares create/destroy/reset/init_late, policy printing, and engine-usage map/offset accessors. Small surface, but it marks ADS as a reusable subsystem rather than an implementation detail buried in GuC init.
