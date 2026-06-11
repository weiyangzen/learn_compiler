## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/vmid/vmid.c`
Purpose: small VMID allocator/cache for display code, mapping a page table base (`ptb`) to a display VM context ID and programming DC when a new mapping is needed.

Important symbols/configuration: `struct core_vmid` wraps public `mod_vmid`, tracks `dc`, `num_vmid`, `num_vmids_available`, `ptb_assigned_to_vmid[MAX_VMID]`, and a copied `base_config`. `mod_vmid_get_for_ptb()` is the main entrypoint: PTB `0` is hard-wired to VMID `0`, otherwise it reuses an existing VMID or allocates/programs one via `dc_setup_vm_context()`. `evict_vmids()` consults `dc_get_vmid_use_vector()` and clears unused entries. `mod_vmid_reset()`, `mod_vmid_create()`, and `mod_vmid_destroy()` manage lifecycle.

Dependencies: `mod_vmid.h`, DC helpers (`dc_get_vmid_use_vector`, `dc_setup_vm_context`), kernel allocation/free helpers, `ASSERT`, `memset`, and `MAX_VMID`.

Integration role: sits between display address-space setup and DC hardware VM context programming; it keeps a software PTB-to-VMID table aligned with hardware usage.

Risks: `mod_vmid_create()` rejects `num_vmid <= 1` but does not clamp/check `num_vmid <= MAX_VMID`, while several loops iterate to `num_vmid` and index `ptb_assigned_to_vmid`, so oversized input would overrun the table. No locking is visible, so concurrent callers would race table/accounting updates. `num_vmids_available` is bookkeeping-only and assumes callers do not double-clear/double-add entries.

Study notes: VMID `0` is treated as the physical-address context; allocatable VMIDs start at `1`. New PTBs inherit `base_config` and only override `page_table_base_addr`.

## `sources/bpf-next/drivers/gpu/drm/amd/include/aldebaran_ip_offset.h`
Purpose: generated SoC address map for Aldebaran IP blocks, exposing base offsets by IP, instance, and segment.

Important symbols/configuration: `MAX_INSTANCE` is `7`, `MAX_SEGMENT` is `6`. `struct IP_BASE_INSTANCE` and `struct IP_BASE` hold segment arrays. The file publishes both structured tables (`ATHUB_BASE`, `CLK_BASE`, `GC_BASE`, `NBIO_BASE`, `UMC_BASE`, `VCN_BASE`, `XGMI*`, etc.) and flattened per-slot macros like `GC_BASE__INST0_SEG2`.

Dependencies: only C data declarations/macros plus `__maybe_unused`.

Integration role: low-level register tooling and ASIC-specific code can derive actual MMIO/SMN register bases without hardcoding offsets in logic. The dual representation suggests both programmatic lookup and preprocessor-based inclusion paths are supported.

Risks: the data is large, repetitive, and effectively hand-opaque; any generator/source mismatch would silently misaddress hardware. The structured constants and macro copies must stay consistent. Zero-filled instance/segment slots appear to encode “not present”, so consumers must not treat zero as a valid base.

Study notes: the visible blocks cover many subsystems beyond graphics core, including fabric, IO, SDMA, MMHUB, MP0/MP1, UMC, VCN, WAFL, and XGMI, which makes this header a central topology description rather than executable logic.

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_acpi.h`
Purpose: ABI-style definitions for AMD ACPI control methods used by the GPU driver, especially ATIF, ATPX, ATRM, and ATCS interactions with SBIOS/chipset firmware.

Important symbols/configuration: packed request/response structs such as `atif_verify_interface`, `atif_system_params`, `atif_sbios_requests`, `atif_qbtc_output`, `atcs_pref_req_input`, and UMA/power-shift structures. Function IDs and feature bits define ACPI protocol surfaces: ATIF notifications and BIOS requests, ATPX mux/power controls for hybrid graphics, and ATCS PCIe/UMA/power-shift services. `static_assert`s tie `ATIF_QBTC_MAX_DATA_POINTS` and `atif_qbtc_data_point` layout to external display-core luminance types.

Dependencies: `<linux/types.h>` and external constants/types `MAX_LUMINANCE_DATA_POINTS` and `struct amdgpu_dm_luminance_data`.

Integration role: shared contract header between amdgpu runtime code and firmware ACPI method parsing/calling. It is layout-sensitive and clearly intended to match AML buffer formats exactly.

Risks: because everything is binary protocol facing, field size/order/packing errors would break firmware communication. The cross-header `static_assert`s are valuable but also create a compile-time coupling to display-core brightness-curve definitions. The comments document richer payloads than some visible structs currently expose (for example newer BIOS request payload extensions), so callers must pair structure versions with firmware expectations carefully.

Study notes: this header is more protocol spec than code. The detailed comments are the authoritative map for ARG0/ARG1/OUTPUT semantics and should be read alongside any caller implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_cper.h`
Purpose: packed definitions for AMD-specific CPER record construction/parsing, covering generic CPER headers plus AMD crashdump and non-standard error sections.

Important symbols/configuration: revision constants (`CPER_HDR_REV_1`, `CPER_SEC_*`), GUIDs for notify types and section types (`CPER_NOTIFY_MCE`, `AMD_CRASHDUMP`, `AMD_GPU_NONSTANDARD_ERROR`, etc.), severity enum `cper_error_severity`, ACA register enum `cper_aca_reg`, and packed record/section structs like `cper_hdr`, `cper_sec_desc`, `cper_sec_nonstd_err`, `cper_sec_crashdump_fatal`, and `cper_sec_crashdump_boot`. `CPER_MAX_OAM_COUNT` bounds boot crashdump message slots.

Dependencies: `<linux/uuid.h>` for `guid_t` and `GUID_INIT`.

Integration role: binary tooling/firmware error-reporting boundary for amdgpu RAS/crashdump flows. The structures are suitable for serializing exact CPER payloads into firmware- or OS-consumable error records.

Risks: heavy use of packed structs, bitfields, fixed-size char arrays, and magic GUIDs makes this extremely ABI-sensitive. Bitfield layout can be compiler-sensitive in general, though in-kernel usage typically assumes the supported toolchain. `record_id` and creator/platform IDs are raw byte arrays, so callers must manage formatting/null-termination explicitly.

Study notes: two section families are visible: non-standard processor-style errors with ACA register dumps, and AMD crashdump sections split into fatal and boot contexts. `CPER_CTX_TYPE_CRASH` and `CPER_CTX_TYPE_BOOT` likely select which body layout to emit.

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_pcie.h`
Purpose: shared PCIe capability bit definitions for driver-side and ASIC-side link speed/width support masks.

Important symbols/configuration: separate masks for system/driver capability bits (`CAIL_PCIE_LINK_SPEED_SUPPORT_*`, `CAIL_PCIE_LINK_WIDTH_SUPPORT_*`) and ASIC hardware capability bits (`CAIL_ASIC_*`). `AMDGPU_DEFAULT_PCIE_GEN_MASK`, `AMDGPU_DEFAULT_PCIE_MLW_MASK`, and `AMDGPU_DEFAULT_ASIC_PCIE_MLW_MASK` define default allowed generations/widths.

Dependencies: none visible beyond the preprocessor.

Integration role: common bit encoding used by power management / PCIe negotiation helpers. The split between upper 16 bits and lower 16 bits is intentional and later consumed by helper code.

Risks: consumers must preserve the mask partitioning correctly; mixing system and ASIC masks would yield wrong capability interpretation. The defaults already encode policy, not just hardware fact, so using them blindly changes behavior.

Study notes: link speed and lane-width support are represented as bitmaps rather than raw numeric maxima, enabling fallback logic to choose alternate supported values.

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_pcie_helpers.h`
Purpose: inline helpers that interpret the PCIe capability masks from `amd_pcie.h` and choose workable generation/lane settings.

Important symbols/configuration: `is_pcie_gen3_supported()` and `is_pcie_gen2_supported()` are simple mask checks. `get_pcie_gen_support()` combines ASIC capability bits and system capability bits to resolve a requested `ns_pcie_gen` to `PP_PCIEGen1/2/3`. `get_pcie_lane_support()` resolves a requested lane count against width capability bits, preferring the requested width, then smaller widths, then larger widths.

Dependencies: `amd_pcie.h`, external `PP_PCIEGen*` constants, `pr_err`, `bool`, and fixed-width integer types.

Integration role: policy glue between raw capability bitfields and the power-management state machine that asks for a target PCIe generation or width.

Risks: `get_pcie_gen_support()` only understands Gen1/2/3 in visible code, even though `amd_pcie.h` defines Gen4/Gen5 bits. `get_pcie_lane_support()` uses literal bit shifting (`0x10000 << i`) rather than named macros, so it is tightly coupled to mask layout. The `if (j > 7)` error check appears unreachable for the loop as written; failure to find a width may silently return the original request.

Study notes: the helper logic treats ASIC-only single-value cases specially, otherwise it falls back to system capability bits and the requested state.

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_shared.h`
Purpose: central shared definitions for amdgpu device/IP-block management, power features, display feature/debug masks, and generic ASIC lifecycle hooks.

Important symbols/configuration: chip/APU flags (`enum amd_chip_flags`, `enum amd_apu_flags`), `enum amd_ip_block_type`, clock/power gating state enums, large CG/PG feature bitsets, powerplay feature mask enum `PP_FEATURE_MASK`, display feature/debug masks (`DC_FEATURE_MASK`, `DC_DEBUG_MASK`), and the core callback vtable `struct amd_ip_funcs`.

Dependencies: `<drm/amd_asic_type.h>`, `<drm/drm_print.h>`, forward declaration of `struct amdgpu_ip_block`, and external `enum amd_dpm_forced_level`.

Integration role: this is a foundational cross-subsystem contract. `amd_ip_funcs` defines the lifecycle ordering and control surface every IP block implementation plugs into for init, suspend/resume, reset, gating, and state dump operations.

Risks: many enums and masks here are policy-facing kernel/module parameters, so value stability matters. `amd_ip_funcs` contains many optional hooks; callers must null-check consistently. The comments establish sequencing expectations, so IP block implementations that violate them can destabilize global init/suspend flows.

Study notes: the most important conceptual piece is the IP-block model: the driver builds an ordered list of functional blocks and drives them through these generic hooks for chip-wide state changes.

## `sources/bpf-next/drivers/gpu/drm/amd/include/amdgpu_reg_state.h`
Purpose: schema for exporting ASIC register state snapshots, especially via sysfs, with typed payloads for XGMI, WAFL, PCIe, and user-defined register groups.

Important symbols/configuration: `enum amdgpu_reg_state` defines state families; `enum amdgpu_sysfs_reg_offset` partitions sysfs-visible ranges in 0x1000 steps. Common headers are `amdgpu_reg_state_header` and `amdgpu_reg_inst_header`. Payload structs use flexible arrays of `amdgpu_smn_reg_data`, with PCIe snapshots also carrying PCI config/error fields. `amdgpu_reginst_size()` computes the storage needed for repeated instance payloads. Helper macros dispatch through `adev->asic_funcs->get_reg_state`.

Dependencies: external `struct amdgpu_device`, `size_t`, and `adev->asic_funcs->get_reg_state` definition elsewhere.

Integration role: ABI-like internal format for collecting and exposing per-instance register dumps. The sysfs init/fini declarations suggest a user-visible debugging interface backed by these layouts.

Risks: all major payload structs use flexible arrays, so allocation size must be computed correctly by callers. The support macro returns `1/0` based only on function-pointer presence, not on specific state-type support. The macros assume `adev->asic_funcs` layout is stable.

Study notes: the schema separates “which state family is this?” from “how many instances and SMN registers does each instance contain?”, making it extensible without changing the transport pattern.

## `sources/bpf-next/drivers/gpu/drm/amd/include/arct_ip_offset.h`
Purpose: generated IP base-address map for the Arcturus-family ASIC, analogous to the Aldebaran offset header but with `MAX_INSTANCE` set to `8`.

Important symbols/configuration: `struct IP_BASE_INSTANCE`, `struct IP_BASE`, and many `static const struct IP_BASE` tables for blocks such as `ATHUB`, `CLK`, `GC`, `MMHUB`, `NBIF0`, `PCIE0`, `SDMA0-7`, `UMC`, `UVD`, `DBGU_IO`, and `RSMU`. Flattened macros mirror each table entry (`*_BASE__INSTx_SEGy`).

Dependencies: `__maybe_unused` and the C preprocessor.

Integration role: a hardware-topology description layer used by lower-level register access code to convert logical IP/instance/segment references into actual base offsets for this ASIC family.

Risks: same duplication risk as other generated offset headers: table and macro copies must remain in sync. Presence is encoded by zeros, so consumers must handle sparse instances safely. Some blocks expose notably different segment layouts than other ASICs, so code must not assume a universal segment meaning.

Study notes: compared with Aldebaran, this map exposes more SDMA instances and uses `NBIF0_BASE` instead of `NBIO_BASE`, reinforcing that these headers are ASIC-specific, not interchangeable.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_1_0_offset.h`
Purpose: generated register-offset header for ATHUB 1.0 blocks, defining per-register offsets within several ATHUB address blocks.

Important symbols/configuration: register macros are grouped by visible blocks `athub_atsdec`, `athub_xpbdec`, and `athub_rpbdec`, each with a commented base address. Examples include ATS control/status/fault registers, VMID-to-PASID mappings (`mmATC_VMID0_PASID_MAPPING` through `mmATC_VMID31_PASID_MAPPING`), PCIe ATS/PASID/page-request controls, XPB routing and BAR programming registers, and RPB arbitration/queue/perfcounter registers. Every register also has a `*_BASE_IDX` macro, all `0` in the visible snippet.

Dependencies: none beyond macro consumers.

Integration role: leaf-level register naming layer used by driver code to access ATHUB hardware without embedding raw offsets. It is one step below the IP base-address headers.

Risks: pure generated constants mean no runtime safeguards; wrong offsets directly imply wrong hardware access. The base-address comments are informational only, so consumers must combine these offsets with the correct ATHUB base from ASIC-specific IP offset headers.

Study notes: the register set shows ATHUB’s responsibilities clearly: ATS translation/fault handling, PASID mapping, PCIe page-request plumbing, routing/XPB configuration, and request-path buffering/arbitration.
