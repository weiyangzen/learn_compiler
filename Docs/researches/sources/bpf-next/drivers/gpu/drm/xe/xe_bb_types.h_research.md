# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_bb_types.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_guc_regs.h`
- Purpose: central MMIO/register-bit definitions for GuC/HuC interaction, DMA loading, doorbells, interrupts, and VF-visible GuC signaling.
- Important symbols: `GUC_STATUS` and boot/auth fields (`GS_AUTH_STATUS_*`, `GS_BOOTROM_*`), doorbell registers (`DRBREGL/U`, `GUC_NUM_DOORBELLS`), DMA programming (`DMA_ADDR_*`, `DMA_CTRL`, `DMA_GUC_WOPCM_OFFSET`), interrupt bits (`GUC_INTR_*`), and packed ABI struct `struct guc_doorbell_info`.
- Dependencies: Linux bitfield helpers via `regs/xe_reg_defs.h`; consumers must understand `XE_REG_OPTION_VF` and `REG_FIELD_PREP/GENMASK`.
- Integration role: used by GuC firmware bring-up, doorbell allocation/enablement, HuC load flow, TLB invalidation, and SR-IOV VF/PF signaling paths.
- Risks: duplicate `GUC_TLB_INV_CR` definition appears twice; many values encode hardware ABI directly, so bit mistakes or platform misuse are high impact. `struct guc_doorbell_info` is layout-sensitive due to `__packed`.
- Study notes: separate “boot/auth/load” registers from “runtime messaging/interrupt” registers; note which offsets are VF-accessible and which are PVC-specific (`PVC_GUC_TLB_INV_DESC*`).

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_hw_error_regs.h`
- Purpose: register map for hardware error reporting/status across GT, SoC, and HEC blocks.
- Important symbols: `HEC_UNCORR_ERR_STATUS()`, `ERR_STAT_GT_{COR,NONFATAL,FATAL}`, vector registers, `PVC_COR_ERR_MASK`, `PVC_FAT_ERR_MASK`, and SoC global/local error status helpers.
- Dependencies: relies on `XE_REG`, `_PICK_EVEN`, `REG_BIT`, and an external `HARDWARE_ERROR_CORRECTABLE` enum/value.
- Integration role: lets error-handling code select the right status/vector register based on severity and hardware block.
- Risks: several helpers are parity-based (`_PICK_EVEN`), so wrong caller convention can silently select the wrong MMIO address. Raw constants vs `XE_REG` wrappers are mixed.
- Study notes: group mentally into HEC uncorrectable FW error reporting, GT summary bits, GT vector registers, and SoC master/slave error status.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_i2c_regs.h`
- Purpose: MMIO definitions for Xe’s I2C bridge/config/memory windows in SoC space.
- Important symbols: `I2C_BRIDGE_OFFSET`, `I2C_CONFIG_SPACE_OFFSET`, remap registers, `I2C_BRIDGE_PCICFGCTL`, `I2C_CONFIG_CMD`, `I2C_CONFIG_PMCSR`.
- Dependencies: uses PCI config offsets from `<linux/pci_regs.h>` and base offsets from `xe_regs.h`.
- Integration role: gives driver code fixed offsets for bridging into I2C-related PCI/config spaces and ACPI interrupt enable control.
- Risks: address math is entirely base-offset driven; any `SOC_BASE` mismatch affects all derived definitions.
- Study notes: this is a thin map header, not protocol logic; interesting part is the split between bridge/config/mem-space windows.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_irq_regs.h`
- Purpose: defines top-level GPU interrupt registers, identity decoding, per-engine masks, and reserved interrupt bits.
- Important symbols: `GFX_MSTR_IRQ`, `GT_INTR_DW(x)`, enable/mask registers, `INTR_IDENTITY_REG(x)` field extractors, and common engine event bits like `GT_CONTEXT_SWITCH_INTERRUPT`.
- Dependencies: `regs/xe_reg_defs.h` for VF tagging and field helpers.
- Integration role: shared register vocabulary for interrupt enablement, decode, and masking across main GT, GuC/GSC, engines, and VF-visible paths.
- Risks: comments note `1900xx` VF accessibility changes after version 12.50; keeping `XE_REG_OPTION_VF` “for simplicity” means consumers must still know platform behavior. Engine bit layouts are dense and overloaded by engine class.
- Study notes: read this as three layers: master summary bits, per-dword engine summaries, and per-source mask/identity decode.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_lrc_layout.h`
- Purpose: symbolic indices for fields inside logical ring context (LRC) images and indirect context state blocks.
- Important symbols: `CTX_*` offsets for ring pointers, timestamps, PDPs, interrupt report pointers, and indirect context fields.
- Dependencies: none beyond compile-time use; values are plain constants.
- Integration role: used when building/parsing context state images submitted to hardware.
- Risks: these are not byte offsets but slot-like indices (`+ 1` pattern), so misuse as raw bytes would be wrong. No type safety.
- Study notes: distinguish primary context image offsets from `INDIRECT_CTX_*` offsets.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_mchbar_regs.h`
- Purpose: exposes MCHBAR mirror registers related to package power, energy, temperature, and RAPL limits.
- Important symbols: `PCU_CR_PACKAGE_POWER_SKU`, `_UNIT`, `_ENERGY_STATUS`, `_TEMPERATURE`, `_RAPL_LIMIT` and associated bitfields.
- Dependencies: `regs/xe_reg_defs.h` plus `GENMASK_ULL`/`REG_GENMASK`.
- Integration role: telemetry/power-management code can read package limits and units from GT-visible mirrored registers instead of direct PCI MCHBAR discovery.
- Risks: fields are unit-encoded; raw values are not usable without applying `*_UNIT`. Comment says mirror location is PCI-config-defined, but this header hardcodes mirrored base only.
- Study notes: most interesting bits are the power/time unit fields and the split X/Y encodings for windows.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_mert_regs.h`
- Purpose: minimal register definitions for MERT/local memory error and TLB invalidation state.
- Important symbols: `MERT_LMEM_CFG`, `MERT_TLB_CT_INTR_ERR_ID_PORT` with category/error-code fields, and `MERT_TLB_INV_DESC_A`.
- Dependencies: `regs/xe_reg_defs.h`.
- Integration role: likely supports fault/error reporting and MERT-side invalidation plumbing for local memory/TLB handling.
- Risks: header is sparse; category codes are hardcoded and partial (`NO_ERROR`, `UNMAPPED_GGTT`, `LMTT_FAULT`), so callers must not assume exhaustiveness.
- Study notes: useful alongside other fault/TLB headers, especially for Xe2/PVC-like memory fault flows.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_oa_regs.h`
- Purpose: register map for OA/performance streaming units across OAR/OAG/OAC/OAM/OAMERT blocks.
- Important symbols: enable/control/status registers (`OAG_OACONTROL`, `OAG_OASTATUS`, `OAM_CONTROL(base)`), buffer pointers, debug bits, and `GT_NOA_ENABLE`.
- Dependencies: uses `XE_REG`, masked-register option, and external base like `MEDIA_GT_GSI_OFFSET`.
- Integration role: consumed by OA/perf metric collection code to configure counters, report format, buffers, trigger behavior, and media/compute instances.
- Risks: multiple OA units have similar but not identical layouts; mixing `OAG` vs `OAM` semantics is easy. Some macros depend on unavailable external constants.
- Study notes: separate “global enable/noa” from “per-unit control/buffer pointers”; `*_USED_BITS` macros indicate which control bits are intentionally programmed.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pcode_regs.h`
- Purpose: PCODE/telemetry-facing GT MMIO register addresses for power/energy and Battlemage thermals/fans.
- Important symbols: PVC package/energy registers and Battlemage `BMG_FAN_*`, `BMG_VRAM_TEMPERATURE_N`, `BMG_PACKAGE_TEMPERATURE`.
- Dependencies: `regs/xe_reg_defs.h`; `BMG_VRAM_TEMPERATURE_N(n)` uses `sizeof(u32)` but this header does not include a type header directly.
- Integration role: read-only interface for platform telemetry, power limits, and temperatures via GT MMIO-visible PCODE space.
- Risks: raw temperature fields include sign and masked payload; consumers must decode signed values correctly.
- Study notes: this is a platform-specific overlay header, especially for PVC and BMG.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pmt.h`
- Purpose: offsets for PMT/telemetry discovery and residency counters on Battlemage.
- Important symbols: `BMG_DISCOVERY_OFFSET`, `PUNIT_TELEMETRY_GUID`, energy package/card masks, residency offsets (`BMG_G2/G6/G7/G8/G10_RESIDENCY_OFFSET`), and PCIe link residency offsets.
- Dependencies: `xe_regs.h` for `SOC_BASE`; `REG_GENMASK64`.
- Integration role: telemetry code can locate PMT discovery blocks and interpret residency/energy records.
- Risks: this is offset-only metadata; correctness depends on external PMT table parsing and data layout.
- Study notes: note distinction between discovery base and telemetry base; offsets here look like payload-relative positions, not full MMIO registers.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_pxp_regs.h`
- Purpose: media-GT PXP/KCR control/status register definitions.
- Important symbols: `KCR_INIT`, `KCR_SIP`, `KCR_GLOBAL_TERMINATE`, and `KCR_INIT_ALLOW_DISPLAY_ME_WRITES`.
- Dependencies: includes `regs/xe_regs.h`.
- Integration role: used by protected-content/session-management code where media GT exists.
- Risks: header explicitly says registers are only valid on platforms with media GT; misuse on main-GT-only platforms would be a bug.
- Study notes: extremely small surface area; focus on enable, session-in-play bitmap, and terminate register.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_reg_defs.h`
- Purpose: foundational register representation layer for Xe MMIO and MCR access.
- Important symbols: `struct xe_reg`, `struct xe_reg_mcr`, `XE_REG_OPTION_MASKED`, `XE_REG_OPTION_VF`, `XE_REG`, `XE_REG_MCR`, and `xe_reg_is_valid()`.
- Dependencies: DRM pick/bit helpers, build-time/log2/size headers.
- Integration role: almost every register header builds on this typed wrapper so register addresses carry metadata (`masked`, `mcr`, `vf`) in one `u32`.
- Risks: `xe_reg_is_valid()` returns false for address 0, so offset zero cannot be represented as “valid”; likely intentional but worth remembering. Bitfield width is tied to `XE_REG_ADDR_MAX` 4 MiB.
- Study notes: key design idea is packing access semantics into the register token instead of out-of-band flags.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_regs.h`
- Purpose: base/common non-block-specific Xe register definitions, especially SoC base and a few global control/telemetry registers.
- Important symbols: `SOC_BASE`, `GU_CNTL*`, `GU_DEBUG`, `VIRTUAL_CTRL_REG`, `XEHP_MTCFG_ADDR`, `GGC`, `DSMBASE`, `STOLEN_RESERVED`, Meteor Lake frequency/state regs, `VF_CAP_REG`, `PVC_RP_STATE_CAP`.
- Dependencies: `regs/xe_reg_defs.h`.
- Integration role: shared base header imported by more specialized register maps and general device-init/runtime code.
- Risks: combines virtualization, stolen memory, frequency, and tile count in one header; consumers must not assume platform universality of every register.
- Study notes: `SOC_BASE` is reused by several other headers; this file is the anchor for SoC-relative address construction.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_soc_remapper_regs.h`
- Purpose: small SoC remapper register header.
- Important symbols: `SG_REMAP_INDEX1`, `SG_REMAP_TELEM_MASK`, `SG_REMAP_SYSCTRL_MASK`.
- Dependencies: `xe_regs.h` for `SOC_BASE`.
- Integration role: likely used to configure/inspect remapped telemetry/system-control windows in SoC space.
- Risks: minimal documentation; meaning of remap fields must come from callers or hardware spec.
- Study notes: pairs naturally with `xe_i2c_regs.h`, which also exposes remap-related SoC registers.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/Makefile`
- Purpose: Kbuild manifest for Xe KUnit objects.
- Important symbols/config: `CONFIG_DRM_XE_KUNIT_TEST` gates both live and normal test modules; `xe_live_test.o` vs `xe_test.o` object lists.
- Dependencies: Kbuild object aggregation, separate module entry files.
- Integration role: decides which test compilation units are linked into “live” hardware-facing versus regular/fake-device KUnit modules.
- Risks: file list here is authoritative for test coverage build-inclusion; omitted test sources will silently not run.
- Study notes: `xe_bo.c`, `xe_dma_buf.c`, `xe_migrate.c`, `xe_mocs.c`, and `xe_guc_g2g_test.c` are live-only.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_args_test.c`
- Purpose: unit tests for preprocessor argument-manipulation macros in `xe_args.h`.
- Important symbols: tests exercise `COUNT_ARGS`, `CALL_ARGS`, `DROP_FIRST_ARG`, `FIRST_ARG`, `LAST_ARG`, `PICK_ARG`, `IF_ARGS`, `ARGS_SEP_COMMA`.
- Dependencies: `kunit/test.h`, macro definitions from `xe_args.h`, and kernel stringification macros.
- Integration role: protects macro metaprogramming behavior used elsewhere in driver code from subtle preprocessor regressions.
- Risks: these are compile-time macro semantics expressed through C expressions; portability issues across preprocessors are a real concern, especially around `IF_ARGS`.
- Study notes: the distinction between direct macro invocation and `CALL_ARGS()` forced expansion is the core behavior under test.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_bo.c`
- Purpose: live KUnit coverage for BO CCS migration, eviction/restore, and shrinker behavior.
- Important symbols: `ccs_test_migrate()`, `evict_test_run_tile()`, `shrink_test_run_device()`, `xe_ccs_migrate_kunit`, `xe_bo_evict_kunit`, `xe_bo_shrink_kunit`.
- Dependencies: real `xe_bo`, `xe_migrate`, `xe_vm`, TTM, fences, PM runtime, and live PCI device parameter generation.
- Integration role: validates end-to-end BO residency transitions and data/CCS integrity on real hardware, including multi-tile/dgfx-specific paths.
- Risks: long-running and stateful; relies on runtime PM, GT resets, eviction/restore correctness, and large memory pressure. Some cleanup is manual and error-path heavy.
- Study notes: three separate concerns are covered here: flat CCS persistence across migration, full-kernel/user BO eviction/restore, and system-memory pressure/shrinker preservation.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_dma_buf.c`
- Purpose: live test matrix for dma-buf export/import behavior within the same driver under different attachment capabilities and residency constraints.
- Important symbols: `p2p_enabled()`, `is_dynamic()`, `check_residency()`, `xe_test_dmabuf_import_same_driver()`, `test_params[]`.
- Dependencies: dma-buf attachment ops, Xe BO residency helpers, PRIME import/export paths, PM runtime, live device enumeration.
- Integration role: checks that import shortcut/reuse, P2P limitations, dynamic invalidate support, and system/VRAM fallbacks behave as intended.
- Risks: behavior depends on config (`CONFIG_PCI_P2PDMA`), attachment ops, and whether devices are forced-different. Expected outcomes intentionally vary by parameter.
- Study notes: `test_params[]` is the real test spec; read that table first, then map the assertions in `check_residency()`.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_gt_sriov_pf_config_kunit.c`
- Purpose: fake-device PF SR-IOV profile tests for fair sharing of contexts, doorbells, GGTT, and local memory across VFs.
- Important symbols: `pf_profile_fair_ctxs/dbs/ggtt/lmem`, `pf_set_admin_mode()`, `pf_set_usable_vram()`, parameter generators for VF count and VRAM size.
- Dependencies: fake PF device init, SR-IOV init, `lmtt_ml_ops`, GuC constants (`GUC_ID_MAX`, `GUC_NUM_DOORBELLS`), size/alignment helpers.
- Integration role: encodes policy expectations for PF resource partitioning under admin-only vs normal mode.
- Risks: strongly tied to sizing heuristics and thresholds; any policy change requires test updates. Several tests assert exact step-function outputs, not just invariants.
- Study notes: this is policy validation, not hardware IO. The most useful pieces are the bucketed expected sizes per VF-count range.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_buf_kunit.c`
- Purpose: unit tests for GuC buffer-cache reservation, addressing, reuse, flush, and RAII helper behavior.
- Important symbols: stubbed `replacement_xe_managed_bo_create_pin_map()`, `xe_guc_buf_reserve/release`, `xe_guc_buf_flush`, `xe_guc_cache_gpu_addr_from_ptr`, `CLASS(xe_guc_buf, ...)`.
- Dependencies: fake Xe device, GGTT init, static stubs, GuC buffer cache implementation.
- Integration role: verifies the driver’s small transient GuC command-buffer allocator without needing real BO allocation behavior.
- Risks: test relies on a simplified replacement BO allocator and fake GGTT nodes; it validates allocator semantics, not full memory-management integration.
- Study notes: reserve/release correctness, non-overlap, and GPU-address lookup are the core behaviors.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_db_mgr_test.c`
- Purpose: unit tests for GuC doorbell ID/range allocator.
- Important symbols: `xe_guc_db_mgr_init`, `xe_guc_db_mgr_reserve_id_locked`, `xe_guc_db_mgr_reserve_range`, `xe_guc_db_mgr_release_*`.
- Dependencies: fake device’s `xe_guc_db_mgr`, mutex discipline, `GUC_NUM_DOORBELLS`.
- Integration role: ensures doorbell manager handles empty/default sizing, reuse, range packing, overlap avoidance, and spare-tail allocation.
- Risks: many tests depend on exact allocator compaction/reuse strategy, not only availability semantics.
- Study notes: `test_range_overlap`, `test_range_compact`, and `test_range_spare` capture the allocator’s intended fragmentation behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_g2g_test.c`
- Purpose: live test harness for GuC-to-GuC (G2G) communication across GTs/tiles, including alternate CTB allocation schemes.
- Important symbols: `xe_guc_g2g_test_notification()`, `g2g_test_send()`, `g2g_slot_flat()`, `g2g_register_flat()`, `g2g_reinit()`, `g2g_run_test()`.
- Dependencies: live GT/GuC CT layer, G2G registration/actions, managed BO allocation, PM runtime, test-only firmware interface.
- Integration role: validates routing, seqno ordering, notification handling, and buffer-placement flexibility for multi-GT systems.
- Risks: high integration complexity; test mutates G2G CTB setup and must restore it. Skips production firmware builds because the test action is unavailable there.
- Study notes: there are really two tests: “default current driver scheme” and “recreate CTBs in host/tile memory and prove messaging still works.”

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_id_mgr_test.c`
- Purpose: unit tests for GuC ID manager quota/bitmap allocator.
- Important symbols: `xe_guc_id_mgr_init`, `xe_guc_id_mgr_reserve[_locked]`, internal helpers `idm_reserve_chunk_locked`, `idm_release_chunk_locked`, `GUC_ID_MAX`.
- Dependencies: fake device’s submission-state ID manager, mutex locking.
- Integration role: checks init bounds, uninitialized behavior, used-count accounting, quota enforcement, and full exhaustion.
- Risks: exercises internal helpers directly, so refactoring allocator internals can require test updates even if external semantics remain stable.
- Study notes: `check_quota()` is the clearest description of the reserve-with-quota contract.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_relay_test.c`
- Purpose: unit tests for SR-IOV GuC relay message validation, transaction building, and loopback behavior for PF and VF paths.
- Important symbols: `relay_test_init()`, `xe_guc_relay_process_guc2pf/vf`, `xe_guc_relay_send_to_vf/pf`, loopback stubs for `xe_guc_ct_send_recv`, test payload/message constants.
- Dependencies: fake PF device, SR-IOV init, static stubs, GuC HXG field definitions from included codebase.
- Integration role: validates framing, length/origin/type checks, relay transaction IDs, VFID propagation, and debug testloop opcodes.
- Risks: tightly coupled to the GuC relay wire format; field-layout changes will break many tests. Some coverage depends on `CONFIG_DRM_XE_DEBUG_SRIOV`.
- Study notes: useful split is “reject malformed transport” vs “successful transaction/loopback behavior”.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_kunit_helpers.c`
- Purpose: common helper layer for allocating fake/live `xe_device` instances for KUnit.
- Important symbols: `xe_kunit_helper_alloc_xe_device()`, `xe_kunit_helper_xe_device_test_init()`, `xe_kunit_helper_xe_device_live_test_init()`, action wrapper `put_xe_pm_runtime`.
- Dependencies: DRM KUnit alloc helpers, fake PCI init, runtime PM, `test->priv` management.
- Integration role: standardizes test fixture creation and cleanup across many suites.
- Risks: `xe_kunit_helper_xe_device_test_init()` temporarily reuses `test->priv` to pass fake-data config, then restores it with a KUnit action; tests that mutate `priv` must understand that pattern.
- Study notes: live tests expect `test->param_value` to already be a real `xe_device *`, unlike fake-device tests.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_kunit_helpers.h`
- Purpose: declarations for KUnit Xe device helper routines.
- Important symbols: prototypes for allocation, fake-device init, and live-device init helpers.
- Dependencies: forward declarations only.
- Integration role: shared include for all test suites building fake or live device fixtures.
- Risks: none beyond API drift between header and helper implementation.
- Study notes: small but central test infrastructure header.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_live_test_mod.c`
- Purpose: live-test module entry aggregating live KUnit suites.
- Important symbols/config: external suite declarations and repeated `kunit_test_suite(...)` registrations.
- Dependencies: only suites compiled into `xe_live_test.o`.
- Integration role: this is the live KUnit module surface for BO, dma-buf, migrate, MOCS, and GuC G2G tests.
- Risks: missing extern/update causes live suite to be unregistered even if compiled elsewhere.
- Study notes: distinct from `xe_test_mod.c`, which is only a metadata module for non-live tests.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_lmtt_test.c`
- Purpose: parameterized unit tests for LMTT ops vtables (`2-level` and `multi-level`).
- Important symbols: `lmtt_ops_params[]`, `test_ops()`, function pointer checks for `lmtt_root_pd_level`, `lmtt_pte_*`, `lmtt_pte_encode`.
- Dependencies: external `xe_lmtt_ops` implementations and `LMTT_PTE_INVALID`.
- Integration role: verifies both ops tables satisfy baseline invariants for page-table geometry and index math.
- Risks: only tests shape/invariants, not full mapping correctness or hardware programming.
- Study notes: useful as an API contract summary for what every `xe_lmtt_ops` implementation must provide.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_migrate.c`
- Purpose: live tests for migration batch execution, clear/copy behavior, and flat-CCS handling during compressed surface moves.
- Important symbols: `xe_migrate_sanity_test()`, `blt_copy()`, `test_clear()`, `test_migrate()`, `xe_validate_ccs_kunit`.
- Dependencies: real migrate engine, batch buffer builder, VM/PT update helpers, fences, BO validation/eviction, flat CCS support.
- Integration role: stress-tests the migration path from command emission up through BO residency and CCS preservation/restoration.
- Risks: highly stateful and hardware-specific; mixes direct batch construction with driver helpers, so failures can come from many layers. Some helper calls depend on internal functions/macros not shown here.
- Study notes: this file covers both “generic migration sanity” and “Xe2 dgfx flat-CCS validation”; they are related but separate concerns.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_mocs.c`
- Purpose: live tests verifying programmed MOCS/L3CC tables and persistence across GT reset.
- Important symbols: `live_mocs_init()`, `read_mocs_table()`, `read_l3cc_table()`, `xe_live_mocs_kernel_kunit`, `xe_live_mocs_reset_kunit`.
- Dependencies: real GT MMIO/MCR access, forcewake, MOCS table generation (`get_mocs_settings`), GT reset.
- Integration role: confirms that runtime-programmed cacheability policy registers match software tables before and after reset.
- Risks: direct MMIO readback requires correct forcewake domain handling; test is skipped for SR-IOV VF.
- Study notes: `live_mocs_init()` logs the table metadata that the later readback functions validate.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci.c`
- Purpose: fake-device parameter generation and description utilities for platform/IP/PCI-ID-oriented KUnit tests, plus fake Xe device initialization.
- Important symbols: `xe_pci_fake_data_desc()`, `xe_pci_graphics_ip_gen_param()`, `xe_pci_media_ip_gen_param()`, `xe_pci_id_gen_param()`, `xe_pci_fake_device_init()`, `xe_pci_live_device_gen_param()`.
- Dependencies: PCI ID tables, device/subplatform descriptors, IP tables, static stubs for `read_gmdid` and tile-count probe.
- Integration role: foundational test plumbing for most fake-device suites and for iterating live devices.
- Risks: this code mirrors driver probe assumptions; stale tables or changed init order can break many tests at once. `xe_pci_live_device_gen_param()` manipulates device refs and must match driver core rules.
- Study notes: `xe_pci_fake_device_init()` is the critical adapter from a small fake-data struct into a minimally initialized `xe_device`.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci_test.c`
- Purpose: structural sanity tests for graphics/media IP descriptors and platform PCI descriptors.
- Important symbols: `check_graphics_ip()`, `check_media_ip()`, `check_platform_desc()`.
- Dependencies: parameter generators from `xe_pci.c`, hardware-engine masks and descriptor fields.
- Integration role: lightweight guardrail ensuring descriptor tables only advertise allowed engine classes and sane configuration bounds.
- Risks: catches table-shape errors, not behavioral probe issues.
- Study notes: useful as a concise statement of what engines are legal on graphics vs media IP descriptors.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci_test.h`
- Purpose: shared fake-device test types and generator declarations.
- Important symbols: `struct xe_pci_fake_data` and all `xe_pci_*_gen_param` / `xe_pci_fake_device_init` prototypes.
- Dependencies: platform/SR-IOV/step enums and KUnit.
- Integration role: common interface between the fake PCI helper implementation and test suites.
- Risks: public test API surface; changes ripple into many tests.
- Study notes: `xe_pci_fake_data` is the minimal knob set for shaping a synthetic `xe_device`.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_rtp_test.c`
- Purpose: KUnit coverage for RTP rule matching and RTP-to-register-save/restore translation/coalescing.
- Important symbols: synthetic register constants, `rtp_to_sr_cases[]`, `rtp_cases[]`, match functions, `xe_rtp_process_to_sr_tests()`, `xe_rtp_process_tests()`.
- Dependencies: fake device init, `xe_reg_sr`, `xe_rtp`, `XE_RTP_RULES/ACTIONS` macros, xarray-based SR storage.
- Integration role: codifies semantics of rule evaluation, `OR` handling, coalescing by register, conflict detection, and active-tracking.
- Risks: very coupled to RTP DSL semantics; if macro grammar or coalescing policy changes, test cases need coordinated updates.
- Study notes: the “to SR” cases are especially valuable because they document what conflicts are dropped vs merged.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_sriov_pf_service_kunit.c`
- Purpose: fake-PF tests for VF/PF service version negotiation.
- Important symbols: `xe_sriov_pf_service_init()`, `pf_negotiate_version()`, and base/latest version assertions.
- Dependencies: fake PF device, SR-IOV init, handshake constants like `VF2PF_HANDSHAKE_MAJOR_ANY`.
- Integration role: validates negotiated ABI-version selection rules around “any”, older/newer minor, and previous/next major cases.
- Risks: tests assume version space is simple; code already has `FIXME` branches for multi-major-version cases.
- Study notes: useful as executable documentation for PF-side version fallback policy.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_test.h`
- Purpose: test-only helper macros and base private-struct tagging for KUnit-aware runtime code.
- Important symbols/config: `enum xe_test_priv_id`, `struct xe_test_priv`, `XE_TEST_DECLARE`, `XE_TEST_ONLY`, `xe_cur_kunit_priv()`, gated by `CONFIG_DRM_XE_KUNIT_TEST`.
- Dependencies: KUnit only when enabled.
- Integration role: lets runtime code detect and safely interpret `current` test-private data without hard-linking production builds to KUnit logic.
- Risks: `xe_cur_kunit_priv()` assumes `test->priv` points to a struct with embedded `xe_test_priv`; misuse across unrelated `priv` payloads returns invalid casts unless ID is checked first.
- Study notes: this is the type-tagging mechanism used by live tests that stash richer params in `kunit->priv`.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_test_mod.c`
- Purpose: metadata-only module definition for non-live Xe KUnit tests.
- Important symbols/config: module author/license/description and `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`.
- Dependencies: none beyond module infrastructure.
- Integration role: provides the module shell for the normal test object built by `tests/Makefile`.
- Risks: unlike `xe_live_test_mod.c`, it does not register suites directly in this file; registration happens in each source via `kunit_test_suite`/`kunit_test_suites`.
- Study notes: mainly packaging boilerplate.

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_wa_test.c`
- Purpose: fake-device test ensuring workarounds and tunings process cleanly into GT register-save/restore state without SR errors.
- Important symbols: `xe_wa_test_init()`, `xe_wa_gt()`, `xe_wa_process_gt()`, `xe_tuning_process_gt()`.
- Dependencies: fake device creation from test parameter, `xe_reg_sr`, workaround/tuning rule processors.
- Integration role: broad regression guard over platform-specific WA/tuning tables for each fake platform case.
- Risks: only asserts zero SR errors; it does not validate exact register outputs, so semantic regressions that still coalesce cleanly may escape.
- Study notes: complements `xe_rtp_test.c`; this is end-to-end WA/tuning processing over real platform descriptors rather than synthetic RTP cases.
