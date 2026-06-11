## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/Makefile`
Purpose: kernel build recipe for the `amdgpu` DRM driver, assembling the core module plus many ASIC/IP-specific object files and optional feature blocks.

Important configuration:
- `ccflags-y` injects include paths across AMD GPU subtrees: `include`, `pm`, `acp`, display/DC, `amdkfd`, and `ras`.
- `GCOV_PROFILE := y` is enabled when `CONFIG_GCOV_PROFILE_AMDGPU` is set.
- `subdir-ccflags-y += -Wno-override-init` locally suppresses a DRM-subsystem warning; `CONFIG_DRM_AMDGPU_WERROR` upgrades warnings to errors.
- `obj-$(CONFIG_DRM_AMDGPU) += amdgpu.o` is the module entry.
- Feature gates pull in major subsystems:
  - `CONFIG_HSA_AMD`: KFD integration via included `amdkfd/Makefile`
  - `CONFIG_DRM_AMD_ACP`: ACP audio/IP support via included `acp/Makefile`
  - `CONFIG_DRM_AMD_DC`: display core via included display Makefile
  - `CONFIG_DRM_AMD_ISP`: ISP blocks
  - `CONFIG_PROC_FS`, `CONFIG_PERF_EVENTS`, `CONFIG_COMPAT`, `CONFIG_ACPI`, `CONFIG_HMM_MIRROR`, `CONFIG_VGA_SWITCHEROO`

Dependencies/integration:
- Includes additional Makefiles from `pm`, `display`, `ras`, `amdkfd`, `acp`; those export lists such as `AMD_POWERPLAY_FILES`, `AMD_DISPLAY_FILES`, `AMD_GPU_RAS_FILES`.
- Central integration point for per-generation IP implementations (`gfx_v*`, `sdma_v*`, `psp_v*`, `gmc_v*`, `umc_v*`, etc.) and board/SoC glue like `aldebaran.o` and `aldebaran_reg_init.o`.

Risks:
- Build composition is highly config-sensitive; missing list variables from included Makefiles would silently break link composition.
- Large unconditional object list increases coupling: edits to shared headers can fan out across many ASIC generations.
- Ordering matters for some generated/linked subsystems, but the Makefile provides little inline rationale.

Study notes:
- Treat this as the driver’s subsystem map: reset, memory, display, firmware, RAS, KFD, ACP, and per-ASIC files are all enumerated here.
- The presence of `aldebaran.o`, `aldebaran_reg_init.o`, `amdgpu_aca.o`, `amdgpu_acp.o`, `amdgpu_acpi.o`, and `amdgpu_amdkfd.o` shows these files are built into the main module, not separate kernel modules.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ObjectID.h`
Purpose: legacy/shared object-ID definitions for BIOS-facing graphics objects: GPU, encoder, connector, router, and generic objects.

Important symbols/configuration:
- Object categories: `GRAPH_OBJECT_TYPE_*`
- Raw IDs: `ENCODER_OBJECT_ID_*`, `CONNECTOR_OBJECT_ID_*`, `ROUTER_OBJECT_ID_*`, `GENERIC_OBJECT_ID_*`
- Bit layout:
  - `OBJECT_ID_MASK`, `ENUM_ID_MASK`, `OBJECT_TYPE_MASK`
  - shifts `OBJECT_ID_SHIFT`, `ENUM_ID_SHIFT`, `OBJECT_TYPE_SHIFT`
- Constructor macro: `CONSTRUCTOBJECTFAMILYID(type, id)`
- Large set of precomposed 16-bit IDs like `ENCODER_INTERNAL_UNIPHY_ENUM_ID1`, `CONNECTOR_DISPLAYPORT_ENUM_ID6`, etc.

Dependencies/integration:
- Pure header macro table; no code dependencies beyond optional `_X86_` packing pragmas.
- Comments repeatedly note “Shared with BIOS”, indicating ABI-like coupling with ATOM BIOS object tables.

Risks:
- Numeric aliases exist: `ENCODER_OBJECT_ID_ALMOND` and `ENCODER_OBJECT_ID_NUTMEG` both use `0x22`, which can be surprising if code assumes uniqueness.
- This is macro-heavy and untyped; misuse can compile cleanly.
- Reserved/deleted gaps suggest historical compatibility constraints rather than clean enum design.

Study notes:
- Useful for decoding ATOM BIOS object tables and connector/encoder routing.
- The file encodes a stable binary/object namespace more than runtime logic; changes here are ABI-sensitive.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran.c`
Purpose: Aldebaran-specific GPU reset control, centered on MODE2 reset and XGMI-aware multi-device recovery.

Important symbols/configuration:
- `aldebaran_is_mode2_default`: defaults to MODE2 on MP1 `13.0.2` when XGMI-connected to CPU.
- `aldebaran_get_reset_handler`: resolves reset method, falling back to `amdgpu_asic_reset_method`.
- `aldebaran_get_ip_block_mask`: reset/suspend scope is mainly `GFX`, `SDMA`, and sometimes `IH`.
- MODE2 flow:
  - `aldebaran_mode2_prepare_hwcontext`
  - `aldebaran_mode2_perform_reset`
  - `aldebaran_mode2_restore_hwcontext`
  - low-level `aldebaran_mode2_reset`
- `aldebaran_async_reset` supports parallel workqueue dispatch for XGMI hives.
- Global handler table `aldebaran_rst_handlers` includes local MODE2 handler and `xgmi_reset_on_init_handler`.

Dependencies/integration:
- Uses core reset infrastructure from `amdgpu_reset.h` and `struct amdgpu_reset_control`.
- Interacts with power/firmware/IP subsystems:
  - SMU/DPM reset and reset-complete wait
  - PSP firmware reload with `psp_load_fw_list`
  - GFXHUB GART re-enable
  - RLC resume
  - RAS clear/resume and late init
  - XGMI topology update
  - IB ring tests as post-reset validation
- Stores control object in `adev->reset_cntl`; initialized/freed by `aldebaran_reset_init/fini`.

Risks:
- Restore sequence is stateful and order-dependent: common block, IH, GFXHUB, firmware, RLC, event wait, block resumes, late init.
- XGMI path takes locks on every device in `reset_device_list`; partial failures can leave mixed `asic_reset_res` states.
- `flush_work` waits on async resets after launching them in parallel; correctness depends on all devices sharing valid reset context/hive data.
- Only selected firmware types are reloaded; this is deliberate but narrow.

Study notes:
- This is a good reference for how AMDGPU’s reset framework is specialized per ASIC.
- The code distinguishes bare metal vs SR-IOV VF and single-node vs multi-node XGMI.
- `AMDGPU_INIT_LEVEL_RESET_RECOVERY` is used to gate partial reinitialization after reset.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran.h`
Purpose: minimal public interface for Aldebaran reset support.

Important symbols:
- `aldebaran_reset_init(struct amdgpu_device *adev)`
- `aldebaran_reset_fini(struct amdgpu_device *adev)`

Dependencies/integration:
- Includes `amdgpu.h`; this header is consumed by ASIC init code that wires reset support into `amdgpu_device`.

Risks:
- Very thin API surface, so behavior is entirely defined by `aldebaran.c`; callers must understand that it allocates/frees `adev->reset_cntl`.

Study notes:
- This header exists only to expose reset lifecycle hooks; no register or IP definitions live here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran_reg_init.c`
Purpose: initializes the `adev->reg_offset` table for Aldebaran IP blocks so soc15-style register access can resolve block/instance-relative MMIO offsets.

Important symbols/configuration:
- `aldebaran_reg_base_init(struct amdgpu_device *adev)`
- Iterates `i = 0 .. MAX_INSTANCE-1`
- Populates `reg_offset[...]` for `GC`, `HDP`, `MMHUB`, `ATHUB`, `NBIO`, `MP0`, `MP1`, `DF`, `OSSSYS`, `SDMA0..4`, `SMUIO`, `THM`, `UMC`, `VCN`
- Sources offsets from generated bases like `GC_BASE.instance[i]` in `aldebaran_ip_offset.h`

Dependencies/integration:
- Depends on `soc15.h`, `soc15_common.h`, and generated IP-offset data.
- Feeds the register accessor macros and helpers declared in `amdgpu.h`.

Risks:
- Comment says only needed blocks are initialized; any omitted block must never be accessed via this table.
- Casts generated base arrays to `uint32_t *`; this is table plumbing, but type safety is weak.
- `MAX_INSTANCE`/block-instance alignment must match the generated offset header.

Study notes:
- This is a standard ASIC bring-up file: no policy, mostly register-map wiring.
- Useful when tracing how `RREG32_SOC15`-style accessors find per-IP offsets.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu.h`
Purpose: central internal header for the AMDGPU driver. It aggregates subsystem headers, module parameters, core structs, macros, inline helpers, reset enums, and function declarations.

Important symbols/configuration:
- Global module parameters: dozens of `extern` tunables such as `amdgpu_gpu_recovery`, `amdgpu_reset_method`, `amdgpu_mes_log_enable`, `amdgpu_user_queue`, `amdgpu_ras_enable`.
- Core enums/structs:
  - `enum amd_reset_method`
  - `struct amdgpu_asic_funcs`
  - `struct amdgpu_device`
  - `struct amdgpu_fpriv`, `struct amdgpu_wb`, `struct amdgpu_clock`, `struct amdgpu_uma_carveout_info`, etc.
- Register access macros: `RREG32`, `WREG32`, PCIe/SMC/UVD variants, `REG_SET_FIELD`, `REG_GET_FIELD`.
- Reset/init helpers: `amdgpu_device_pre_asic_reset`, `amdgpu_do_asic_reset`, `amdgpu_set_init_level`, `amdgpu_ip_version`.
- Inline conversion helpers: `drm_to_adev`, `adev_to_drm`, `amdgpu_ttm_adev`, `amdgpu_is_multi_aid`.

Dependencies/integration:
- Includes nearly every major AMDGPU subsystem header plus Linux/DRM/TTM/KFD interfaces.
- `struct amdgpu_device` is the driver’s master object, embedding almost every IP block (`gmc`, `gfx`, `sdma`, `psp`, `ras`, `aca`, `kfd`, display, etc.).
- Many files in this manifest consume fields defined here:
  - `aldebaran.c` uses reset, firmware, IP block, XGMI, RAS, `aid_mask`
  - `amdgpu_aca.c` uses `adev->aca`, `adev->cper`, debug flags
  - `amdgpu_acp.c` uses `adev->acp`
  - `amdgpu_acpi.c` uses ACPI, display, PM, flags
  - `amdgpu_amdkfd.c` uses KFD, doorbell, GFX/SDMA/VM manager state

Risks:
- Extremely high coupling and rebuild surface.
- Many public fields expose internal state directly instead of via accessors, making lifecycle/order bugs easier.
- Macro-heavy register access layer can obscure callsites and typing.

Study notes:
- Read `struct amdgpu_device` as the canonical map of driver-owned state.
- `enum amd_reset_method` comments are important: they explain semantic differences between MODE1/MODE2/BACO/PCI reset paths.
- `amdgpu_ip_version()` masks off low 8 bits; callers that need full subrevision must use `amdgpu_ip_version_full()`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_aca.c`
Purpose: implements ACA (Accelerator Check Architecture) collection, parsing, caching, dispatch, sysfs/debugfs exposure, and CPER generation for SMU-reported machine-check-style errors.

Important symbols/configuration:
- ACA hardware matching table `aca_hwid_mcatypes` maps logical ACA HWIP types to `(hwid, mcatype)`.
- Bank lifecycle helpers:
  - `aca_banks_init`, `aca_banks_add_bank`, `aca_banks_release`
  - `aca_smu_get_valid_aca_count`, `aca_smu_get_valid_aca_banks`
- Dispatch/parsing:
  - `aca_bank_hwip_is_matched`
  - `aca_bank_is_valid`
  - `aca_bank_parser`
  - `aca_dispatch_bank`, `aca_dispatch_banks`
- Error cache:
  - `aca_error_cache_log_bank_error`
  - `amdgpu_aca_get_error_data`
  - per-type lists protected by `struct aca_error.lock`
- Control/debug:
  - `amdgpu_aca_init/fini/reset`
  - `amdgpu_aca_add_handle/remove_handle`
  - `amdgpu_aca_set_smu_funcs`
  - `amdgpu_aca_smu_set_debug_mode`
  - debugfs files `aca_debug_mode`, `aca_ue_dump`, `aca_ce_dump`

Dependencies/integration:
- Depends on `amdgpu_aca.h` types, `amdgpu_ras.h`, and CPER helpers in `adev->cper`.
- Uses SMU callbacks via `struct aca_smu_funcs` to fetch bank counts/data and parse error codes.
- Integrates with RAS query/statistics via `struct ras_err_data`, `struct ras_query_context`, and `amdgpu_ras_error_statistic_*`.
- Adds sysfs files under the `ras` group on `adev->dev->kobj`.

Risks:
- Deferred errors are special-cased: `ACA_BANK_ERR_IS_DEFFERED` is intentionally spelled that way in both C and header; typo is part of API surface inside this code.
- `find_bank_error` groups only by `socket_id` and `die_id`; multiple bank origins within the same die/socket aggregate together.
- UE update suppression relies on `atomic_cmpxchg` and `amdgpu_ras_intr_triggered()`; repeated polling semantics are subtle.
- `amdgpu_aca_get_error_data` has a suspicious validity check: `if (aca_handle_is_valid(handle)) return -EOPNOTSUPP;` even though `aca_handle_is_valid` returns true for a non-empty, initialized-looking handle only when `mask` is nonzero and node list is empty check fails inverse; worth auditing carefully.

Study notes:
- The design is two-stage: SMU banks are fetched, then dispatched to per-HWIP handlers that parse and cache counts, then higher-level RAS queries drain the cache.
- CPER generation treats UEs and CEs differently: UEs mostly become separate records; CEs can be combined.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_aca.h`
Purpose: public internal definitions for ACA register decoding, error types, handle registration, and SMU callback interfaces.

Important symbols/configuration:
- Register field extractors:
  - `ACA_REG__STATUS__*`
  - `ACA_REG__IPID__*`
  - `ACA_REG__MISC0__*`
  - `ACA_REG__SYND__ERRORINFORMATION`
- Error grouping:
  - `enum aca_error_type`: `UE`, `CE`, `DEFERRED`
  - `enum aca_smu_type`: `UE`, `CE`
- Matching and transport structs:
  - `struct aca_bank`, `aca_banks`, `aca_bank_info`
  - `struct aca_handle`, `aca_handle_manager`
  - `struct aca_bank_ops`
  - `struct aca_smu_funcs`
  - `struct amdgpu_aca`
- Macro `ACA_BANK_ERR_IS_DEFFERED(bank)` classifies deferred/poison cases.

Dependencies/integration:
- Used by `amdgpu_aca.c` and any per-source RAS/ACA handlers registering with `amdgpu_aca_add_handle`.
- Forward-declares `ras_err_data` and `ras_query_context`, keeping this header lighter than `amdgpu.h`.

Risks:
- Field extraction macros assume register format stability.
- `ACA_ERROR_*_MASK` depends on `BIT_MASK(...)`; correctness depends on that macro’s definition elsewhere.
- `ACA_HWIP_TYPE_UNKNOW` is misspelled; callers must match the exact token.

Study notes:
- This header is the ACA contract: SMU providers fill `struct aca_smu_funcs`, IP-specific consumers provide `struct aca_bank_ops`.
- `socket_id`/`die_id` are derived from `IPID` encoding, not from PCI topology.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acp.c`
Purpose: AMD Audio Co-Processor IP block integration inside AMDGPU, including init/fini, power-domain control, MFD child creation, and low-level ACP reset/clock sequencing.

Important symbols/configuration:
- IP block entrypoints: `acp_sw_init/fini`, `acp_hw_init/fini`, `acp_suspend/resume`, `acp_set_powergating_state`
- Power-domain wrapper: local `struct acp_pm_domain`, `acp_poweroff`, `acp_poweron`
- Quirk table `acp_quirk_table` sets `acp_machine_id = ST_JADEITE` for specific DMI systems.
- MFD/resource layout differs by platform:
  - `ST_JADEITE`: 2 child cells, 3 resources
  - default: 4 child cells, 5 resources
- Exported IP block descriptor: `const struct amdgpu_ip_block_version acp_ip_block`

Dependencies/integration:
- Uses CGS accessors and `amd_acp_hw_init` via `acp_gfx_if.h`.
- Talks to SMU power gating via `amdgpu_dpm_set_powergating_by_smu`.
- Creates Linux MFD child devices like `acp_audio_dma` and `designware-i2s`, with `struct resource` and `struct i2s_platform_data`.
- Stores runtime state in `adev->acp` from `amdgpu_acp.h`.

Risks:
- Resource allocation and cleanup are hand-rolled across several branches; failure paths must keep `i2s_pdata`, `acp_res`, `acp_cell`, and `acp_genpd` consistent.
- `i2s_pdata` is freed only on failure; after successful `mfd_add_devices`, ownership depends on MFD/platform-device semantics and is not documented here.
- `acp_hw_fini` waits for status after disabling the clock but checks `if (val & 0x1) break;`, which looks asymmetrical with init and may warrant review.
- ACP absence is signaled by `amd_acp_hw_init` returning `-ENODEV`; the driver then power-gates ACP and treats it as non-fatal.

Study notes:
- This is a hybrid GPU/audio integration file: AMDGPU is acting as the parent for ACP child devices.
- Good file to study Linux MFD + generic PM domain integration inside a DRM driver.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acp.h`
Purpose: internal ACP state container and exported IP-block declaration.

Important symbols:
- `struct amdgpu_acp` holds:
  - `parent`
  - `cgs_device`
  - `private`
  - `acp_cell`
  - `acp_res`
  - `acp_genpd`
- `extern const struct amdgpu_ip_block_version acp_ip_block`

Dependencies/integration:
- Included by `amdgpu.h`; `struct amdgpu_device` embeds `struct amdgpu_acp` when `CONFIG_DRM_AMD_ACP` is enabled.
- Pairs directly with `amdgpu_acp.c`.

Risks:
- `struct acp_pm_domain` is opaque here and defined in the C file, so consumers cannot inspect PM-domain internals.
- Ownership/lifetime of `acp_cell` and `acp_res` is manual.

Study notes:
- Minimal header; the real behavior lives entirely in `amdgpu_acp.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acpi.c`
Purpose: ACPI integration for AMDGPU, covering ATIF/ATCS firmware interfaces, SBIOS notifications, PCIe performance/power-shift requests, XCC/XCP ACPI enumeration, NUMA/TMR queries, and suspend-state helpers.

Important symbols/configuration:
- ATIF support:
  - `amdgpu_atif_call`
  - `amdgpu_atif_verify_interface`
  - notification parsing and `amdgpu_atif_handler`
  - backlight caps query via `amdgpu_atif_query_backlight_caps`
- ATCS support:
  - `amdgpu_atcs_call`
  - `amdgpu_atcs_verify_interface`
  - `amdgpu_acpi_pcie_performance_request`
  - `amdgpu_acpi_power_shift_control`
  - `amdgpu_acpi_set_uma_allocation_size`
- XCC/XCP enumeration:
  - DSM GUID `amd_xcc_dsm_guid`
  - `amdgpu_acpi_enumerate_xcc`
  - per-device/per-XCC structs `amdgpu_acpi_dev_info`, `amdgpu_acpi_xcc_info`
  - getters `amdgpu_acpi_get_tmr_info`, `amdgpu_acpi_get_mem_info`
- Lifecycle:
  - `amdgpu_acpi_detect`, `amdgpu_acpi_release`, `amdgpu_acpi_init`, `amdgpu_acpi_fini`
- Suspend helpers:
  - `amdgpu_acpi_should_gpu_reset`
  - `amdgpu_acpi_is_s3_active`
  - `amdgpu_acpi_is_s0ix_active`

Dependencies/integration:
- Heavily uses Linux ACPI core, PCI, backlight, power supply, PM runtime/suspend, and xarray.
- Integrates with display/DC backlight devices, power-management handler `amdgpu_pm_acpi_event_handler`, and PCIe power/perf controls.
- For XCC support, builds an ACPI-derived topology database keyed by SBDF and queried later by device code.

Risks:
- Global singleton state `amdgpu_acpi_priv` and global lists/xarray make this effectively driver-global, not per-device.
- ATIF/ATCS buffer parsing depends on firmware-provided lengths and packed binary layouts.
- `amdgpu_acpi_enumerate_xcc` assumes HID sequence continuity (`AMD3000` upward); missing one stops further probing.
- Notification handling overloads generic ACPI video events and must suppress them with `NOTIFY_BAD` to avoid userspace confusion.

Study notes:
- This file is the firmware-policy bridge: it does little GPU hardware programming directly but strongly influences reset, backlight, PCIe, SmartShift, UMA, and XCC topology behavior.
- The XCC DSM path is separate from classic ATIF/ATCS laptop/desktop ACPI methods.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_afmt.c`
Purpose: HDMI/AFMT audio clock regeneration helper, returning N/CTS values for standard or arbitrary pixel clocks.

Important symbols/configuration:
- Precomputed table `amdgpu_afmt_predefined_acr[]` for common clocks.
- `amdgpu_afmt_calc_cts(clock, CTS, N, freq)` computes reduced and scaled ACR parameters using `gcd`.
- Public API `amdgpu_afmt_acr(uint32_t clock)` returns `struct amdgpu_afmt_acr`.

Dependencies/integration:
- Uses Linux `gcd` helper and HDMI-related includes.
- Declared in `amdgpu.h`; used by display/audio programming code that needs HDMI ACR values.

Risks:
- For odd clocks, computed values may be out of spec; the function explicitly warns when `N` is too small or too large.
- Integer math is deliberate and compact, but correctness depends on clock units matching the table/comments.

Study notes:
- Simple, self-contained utility.
- Good example of table-first, formula-fallback logic in display driver code.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd.c`
Purpose: bridge layer between AMDGPU and KFD/ROCm compute runtime, covering device probe/init, memory management helpers, reset/suspend/resume hooks, doorbell sharing, queue submission, and compute-specific queries.

Important symbols/configuration:
- Global KFD lifecycle:
  - `amdgpu_amdkfd_init/fini`
  - global `amdgpu_amdkfd_total_mem_size`
  - `kfd_initialized`
- Device lifecycle:
  - `amdgpu_amdkfd_device_probe`
  - `amdgpu_amdkfd_device_init`
  - `amdgpu_amdkfd_device_fini_sw`
  - DRM client creation via `amdgpu_amdkfd_drm_client_create`
- Reset integration:
  - async work `amdgpu_amdkfd_reset_work`
  - `amdgpu_amdkfd_pre_reset`, `amdgpu_amdkfd_post_reset`, `amdgpu_amdkfd_gpu_reset`
- Resource/memory helpers:
  - `amdgpu_doorbell_get_kfd_info`
  - `amdgpu_amdkfd_alloc_kernel_mem/free_kernel_mem`
  - `amdgpu_amdkfd_alloc_gws/free_gws`
  - `amdgpu_amdkfd_get_dmabuf_info`
  - `amdgpu_amdkfd_xcp_memory_size`
- Runtime queries/actions:
  - firmware version lookup
  - local memory info
  - PCIe bandwidth estimate
  - direct IB submission
  - compute idle/GFXOFF control
  - HIQ unmap
  - KFD scheduling helpers

Dependencies/integration:
- Depends on KFD entrypoints `kgd2kfd_*`, doorbell state, GFX/SDMA topology, VM manager, RAS/UMC/reset domains, and DRM client infrastructure.
- Uses `adev->kfd`, `adev->doorbell`, `adev->gfx`, `adev->sdma`, `adev->gmc`, `adev->xcp_mgr`, `adev->reset_domain`.
- Bridges graphics driver objects (`amdgpu_bo`, `amdgpu_job`, `amdgpu_ring`) to compute runtime expectations.

Risks:
- Global `amdgpu_amdkfd_total_mem_size` is incrementally updated per device; correctness depends on balanced init/fini across probe failures and hot-unplug paths.
- Doorbell ownership differs sharply when `enable_mes` is true: KFD no longer gets aperture size/offset details.
- `amdgpu_amdkfd_submit_ib` submits a raw IB and waits synchronously; error handling is narrow and intended for controlled KFD-side operations, not general graphics paths.
- `amdgpu_amdkfd_unmap_hiq` allocates temporary `ring`/`ring_funcs` objects to drive KIQ unmap; unusual pattern, worth auditing for lifetime assumptions.
- Many helpers early-return if `adev->kfd.dev` or `init_complete` is absent, so behavior depends heavily on initialization phase.

Study notes:
- This file is the main glue between AMDGPU and the compute stack, not the compute implementation itself.
- Key conceptual areas: doorbell partitioning, VMID/queue sharing, reset coordination, and how KFD reuses AMDGPU BO/ring/job infrastructure.
