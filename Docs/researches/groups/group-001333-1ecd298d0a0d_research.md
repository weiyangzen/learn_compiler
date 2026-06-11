## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xcp.h`
- Declares the XCP partitioning model for AMDGPU: partition modes, per-partition IP/resource metadata, the `amdgpu_xcp` object, and the top-level `amdgpu_xcp_mgr`.
- Key symbols are `MAX_XCP`, `XCP_INST_MASK()`, `enum AMDGPU_XCP_IP_BLOCK`, `enum amdgpu_xcp_res_id`, `struct amdgpu_xcp_mgr_funcs`, and the exported lifecycle/scheduler/sysfs helpers such as `amdgpu_xcp_mgr_init()`, `amdgpu_xcp_switch_partition_mode()`, and `amdgpu_xcp_select_scheds()`. It depends on DRM scheduling state, `amdgpu_ctx`, Linux kobjects, mutexes, and xarrays.
- Integration role: this is the contract that ASIC-specific code fills via `amdgpu_xcp_mgr_funcs` to describe how GFX/SDMA/VCN instances are split across compute partitions. Risk/study note: mode sentinels include negative values (`AMDGPU_XCP_MODE_NONE`, `..._TRANS`) while `amdgpu_xcp_cfg.mode` is `u8`, so any direct storage/comparison against signed sentinels needs care.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xgmi.c`
- Implements XGMI hive management, link-status helpers, sysfs exposure, topology initialization, bandwidth/hops queries, RAS/ACA error accounting, and reset-on-init behavior for multi-GPU hives.
- Important paths include `amdgpu_get_xgmi_hive()` / `amdgpu_put_xgmi_hive()`, `amdgpu_xgmi_add_device()` / `remove_device()`, `amdgpu_get_xgmi_link_status()`, `amdgpu_xgmi_get_bandwidth()`, the sysfs `xgmi_*` show functions, and the XGMI RAS hooks (`amdgpu_xgmi_ras_sw_init`, `amdgpu_xgmi_query_ras_error_count`, ACA parsers). Dependencies are broad: PSP XGMI services, reset domains, task barriers, SR-IOV checks, sysfs/kobject APIs, SMN/PCIe register access, and the RAS framework.
- Integration role: this is the runtime coordinator between per-device `adev->gmc.xgmi` state and cross-device hive behavior. Risks/study notes: `amdgpu_xgmi_set_pstate()` currently returns early with pstate switching effectively disabled; sysfs creation/removal has several partial-failure paths; legacy and v6.4+ RAS handling are split and need version-aware reading.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xgmi.h`
- Header for XGMI hive state, link/bandwidth query APIs, and the per-device `struct amdgpu_xgmi` descriptor stored under `adev->gmc`.
- Important types are `struct amdgpu_hive_info`, `struct amdgpu_pcs_ras_field`, `enum amdgpu_xgmi_bw_mode`, `enum amdgpu_xgmi_bw_unit`, and `struct amdgpu_xgmi_ras`. It exposes public helpers for hive lifetime, topology update, bandwidth/hops, reset-on-init, NPS change requests, and early init.
- Integration role: shared declaration layer between core AMDGPU, PSP/XGMI control, and RAS code. Study note: `DEFINE_FREE(xgmi_put_hive, ...)` enables scoped cleanup of hive refs, so ownership conventions matter when reading callers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgv_sriovmsg.h`
- Defines the SR-IOV shared-memory ABI between PF and VF: layout versions, offsets/sizes, PF2VF and VF2PF message payloads, mailbox opcodes, RAS telemetry payloads, and init-data headers.
- Important ABI objects are `struct amd_sriov_msg_init_data_header`, `struct amd_sriov_msg_pf2vf_info`, `struct amd_sriov_msg_vf2pf_info`, the feature/capability unions, mailbox request/response enums, and `struct amdsriov_ras_telemetry`. The file uses `#pragma pack(push, 1)` and `_Static_assert` to guarantee exact 1 KB mailbox sizing and telemetry bounds.
- Integration role: wire-format contract for virtualization firmware/driver communication. Risks/study notes: this is highly ABI-sensitive code, especially the packed bitfields/unions and reserved-array sizing; any field reorder/resize is protocol-breaking.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aqua_vanjaram.c`
- Provides Aqua Vanjaram SoC-specific setup for doorbells, AID/instance discovery, XCP partition logic, memory-partition mapping, IP map initialization, and several register-state dump formats.
- Important symbols are `aqua_vanjaram_xcp_funcs`, `aqua_vanjaram_init_soc_config()`, `aqua_vanjaram_switch_partition_mode()`, `aqua_vanjaram_get_xcp_res_info()`, and the `aqua_vanjaram_read_*_state()` helpers for PCIE/XGMI/WAFL/USR register capture. Dependencies include gfxhub/gfx/sdma XCP function tables, ACPI NUMA queries, GMC partition hooks, `amdgpu_reg_state` layout structs, and SMN access helpers.
- Integration role: ASIC backend plugged into the generic XCP manager and register-state infrastructure. Risks/study notes: VCN XCP IP funcs are explicitly left TODO; several dump builders publish fixed `num_instances` maxima rather than discovered counts, so consumers must trust instance headers rather than assume all records are populated.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/arct_reg_init.c`
- Initializes `adev->reg_offset[hwip][instance]` for Arcturus-family hardware using generated base tables from `arct_ip_offset.h`.
- The single exported routine, `arct_reg_base_init()`, fills offsets for GC, HDP, MMHUB, ATHUB, NBIO, MP0/1, UVD, DF, OSSSYS, SDMA0-7, SMUIO, THM, UMC, and RSMU across `MAX_INSTANCE`.
- Integration role: low-level prerequisite for later `SOC15` register accessor macros to resolve per-IP base offsets. Study note: the comment explicitly says only driver-needed IP blocks are initialized, so missing blocks are intentional rather than accidental.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v1_0.c`
- Implements ATHUB clock-gating control for older IP versions by toggling `mmATHUB_MISC_CNTL` bits for medium-grain clock gating and light sleep.
- Core routines are `athub_v1_0_set_clockgating()` and `athub_v1_0_get_clockgating()`, with helpers `athub_update_medium_grain_clock_gating()` and `athub_update_medium_grain_light_sleep()`. Dependencies are `soc15` register macros, generated ATHUB masks/offsets, and `adev->cg_flags`.
- Integration role: versioned ATHUB backend chosen by IP version. Risk/study note: `get_clockgating()` ORs into `*flags` instead of initializing it, so callers must zero the output first.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v1_0.h`
- Minimal interface header for the v1.0 ATHUB backend.
- Exposes only `athub_v1_0_set_clockgating()` and `athub_v1_0_get_clockgating()`.
- Integration role: lets higher-level IP block code dispatch clock-gating operations without seeing implementation details.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v2_0.c`
- Same functional area as v1.0, but tuned for ATHUB IP v1.3.1/2.0.x and with slightly stricter early exits when capability flags are absent.
- Key routines are `athub_v2_0_update_medium_grain_clock_gating()`, `athub_v2_0_update_medium_grain_light_sleep()`, `athub_v2_0_set_clockgating()`, and `athub_v2_0_get_clockgating()`. Dependencies are the v2.0 generated register headers and SOC15 accessors.
- Integration role: per-IP specialization for ATHUB power gating. Study note: unlike v1.0, helpers return immediately if the relevant capability flag is not enabled, reducing unnecessary register traffic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v2_0.h`
- Declares the public clock-gating entry points for the ATHUB v2.0 implementation.
- Exports `athub_v2_0_set_clockgating()` and `athub_v2_0_get_clockgating()`.
- Integration role: simple dispatch surface for IP-version selection.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v2_1.c`
- Implements ATHUB clock-gating for IP versions 2.1.x and 2.4.0 using the same `ATHUB_MISC_CNTL` gate/LS bits as earlier variants.
- Important functions are `athub_v2_1_set_clockgating()` and `athub_v2_1_get_clockgating()`, plus the local update helpers. It depends on generated v2.1 offsets/masks and `adev->cg_flags`.
- Integration role: another narrow per-generation backend. Study note: behavior is nearly identical to v1.0, so the main thing to study is the supported IP-version matrix rather than algorithmic differences.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v2_1.h`
- Header for the ATHUB v2.1 clock-gating backend.
- Declares `athub_v2_1_set_clockgating()` and `athub_v2_1_get_clockgating()`.
- Integration role: public prototypes only.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v3_0.c`
- ATHUB clock-gating backend for IP v3.x, with an extra abstraction layer because some versions moved the `ATHUB_MISC_CNTL` register number.
- Important symbols are `athub_v3_0_get_cg_cntl()`, `athub_v3_0_set_cg_cntl()`, and the exported set/get routines. Dependencies are generated ATHUB headers, `navi10_enum.h`, and SOC15 register access.
- Integration role: hides per-version register address differences from the common caller. Risk/study note: capability checks changed to `AMD_CG_SUPPORT_ATHUB_*` rather than MC/HDP flags, so callers need the newer flag semantics set correctly.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v3_0.h`
- Prototype header for the ATHUB v3.0 backend.
- Exposes `athub_v3_0_set_clockgating()` and `athub_v3_0_get_clockgating()`.
- Integration role: shared declaration for callers selecting ATHUB v3 operations.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v4_1_0.c`
- Latest visible ATHUB backend here, limited to IP version 4.1.0 and using local wrappers for `ATHUB_MISC_CNTL`.
- Key routines are `athub_v4_1_0_get_cg_cntl()`, `athub_v4_1_0_set_cg_cntl()`, and the exported set/get helpers. Dependencies are the v4.1.0 register headers and SOC15 accessors.
- Integration role: version-specific power-management adapter. Study note: unsupported versions return `0` from the getter path, so misuse from the wrong IP version could look like “all gating disabled” rather than a hard failure.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v4_1_0.h`
- Declares the ATHUB v4.1.0 clock-gating interface.
- Exports `athub_v4_1_0_set_clockgating()` and `athub_v4_1_0_get_clockgating()`.
- Integration role: public prototypes only.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atom.c`
- Implements the ATOM BIOS interpreter: parses ROM tables, extracts VBIOS metadata, indexes indirect-I/O tables, and executes ATOM bytecode against register/PLL/MC/scratch callbacks.
- Important internals are `atom_exec_context`, the operand helpers (`atom_get_src*`, `atom_get_dst`, `atom_put_dst`), `opcode_table`, `atom_iio_execute()`, `amdgpu_atom_execute_table_locked()`, and `amdgpu_atom_parse()`. Dependencies include firmware layout macros from `atom.h`, VBIOS structs from `atomfirmware.h`/`atombios.h`, card callback hooks in `struct card_info`, and kernel timing/allocation helpers.
- Integration role: this is the legacy firmware scripting engine used by display, clocks, and board-init code. Risks/study notes: several opcodes are stubbed (`repeat`, `savereg`, `restorereg`); PCI/SYSIO access modes are unimplemented; execution is firmware-driven and guarded mainly by a 20-second loop timeout plus bounds checks around PS/WS/scratch.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atom.h`
- Central ATOM BIOS interface header defining ROM offsets, opcode/operand encodings, interpreter constants, `struct card_info`, and `struct atom_context`.
- Important symbols include the ATOM table pointer macros, operand kinds (`ATOM_ARG_*`), source alignment encodings, IIO opcodes, `ATOM_OP_EOT`, and the public APIs `amdgpu_atom_parse()`, `amdgpu_atom_execute_table()`, and the header parsers. It also pulls in `atom-types.h`, `atombios.h`, and `ObjectID.h`.
- Integration role: shared contract between ATOM consumers and the interpreter. Study note: `atom_context` owns scratch/register/IIO execution state, so callers using `amdgpu_atom_execute_table()` rely on its mutex and state-reset behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_crtc.c`
- Wraps ATOM command tables for CRTC/display programming: overscan, scaler mode, lock/blank/enable/powergate, DTD timing, display-engine clocks, PLL adjustment, and spread-spectrum handling.
- Key functions are `amdgpu_atombios_crtc_overscan_setup()`, `..._set_dtd_timing()`, `..._adjust_pll()`, `..._program_pll()`, `..._prepare_pll()`, and `..._set_pll()`. Dependencies include DRM CRTC/mode structs, encoder/connector private AMDGPU types, ATOM command-table argument structs, `amdgpu_pll_compute()`, and various atombios helper functions.
- Integration role: legacy display modeset path that translates DRM state into firmware table invocations. Risks/study notes: table-version branching is extensive and unknown revisions hard-fail; HDMI deep-color handling has comments about mismatched ATOM defines; the programming flow is multi-stage and stateful, so `prepare_pll()` and `set_pll()` should be studied together.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_crtc.h`
- Public header for the ATOM-based CRTC helper layer.
- Declares firmware-backed setup functions for overscan, scaler, blanking, power gating, DTD timing, DCE clocks, PLL programming, and PLL preparation.
- Integration role: lets higher display code call the ATOM-backed implementation without embedding table details.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_dp.c`
- Implements ATOM-backed DisplayPort support: AUX transactions over ATOM tables, DPCD capability fetch, sink/panel mode probing, link-configuration selection, RX power control, and full link training.
- Important pieces are `amdgpu_atombios_dp_process_aux_ch()`, `amdgpu_atombios_dp_aux_transfer()`, `amdgpu_atombios_dp_get_dpcd()`, `amdgpu_atombios_dp_set_link_config()`, `amdgpu_atombios_dp_mode_valid_helper()`, and the training sequence helpers (`..._link_train_init/cr/ce/finish`). Dependencies include DRM DP helpers, ATOM command tables, DIG encoder setup helpers, and connector-private DPCD/link-state caches.
- Integration role: bridges standard DRM DP flows to older ATOM firmware command interfaces. Risks/study notes: AUX messages are limited to 16 payload bytes by the scratch-buffer protocol; supported link-rate search tops out at 5.4 Gbps; link training logic assumes classic TPS1/2/3 DP rather than newer UHBR-era flows.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_dp.h`
- Header for the ATOM-based DP helper module.
- Declares AUX init, sink-type and DPCD fetch, panel-mode and link-config selection, mode validation, RX power control, and link-training entry points.
- Integration role: public interface between connector/encoder code and the ATOM DP implementation.
