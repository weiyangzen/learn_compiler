## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15.c`
- Purpose: common SoC bring-up/support layer for GFX9-era AMD GPUs/APUs. It binds `amdgpu_asic_funcs` and `amd_ip_funcs`, exposes register access helpers, reset selection, doorbell setup, PCIe counters, clock/power gating hooks, and per-IP-version video codec capability tables.
- Important symbols/configuration: `soc15_query_video_codecs`, `soc15_asic_reset_method`, `soc15_asic_reset`, `soc15_common_early_init`, `soc15_common_hw_init`, `soc15_program_register_sequence`, `soc15_get_pcie_usage`, `vega10_common_ip_block`, and the three ASIC func tables `soc15_asic_funcs`, `vega20_asic_funcs`, `aqua_vanjaram_asic_funcs`.
- Dependencies: heavily depends on `adev->nbio/df/hdp/smuio/gfx/ras` function tables, `amdgpu_ip_version()`, SR-IOV helpers, RAS/XGMI state, and `SOC15_*` register macros from `soc15_common.h`. Uses many generated offset/shmask headers to make register names ABI-stable.
- Integration role: this is the dispatch point that maps GC/NBIO/MP/UVD/VCE IP versions to device behavior: clock-gating flags, power-gating flags, external revision IDs, reset policy, codec exposure, and late init of doorbells/mailboxes/interrupt routing.
- Risks: many branches are version-fragile and table-driven; missing an `IP_VERSION()` case yields `-EINVAL` or wrong feature exposure. Several routines are stubs or placeholders (`soc15_read_disabled_bios`, UVD/VCE clock setters, powergating setter), so callers must tolerate partial implementation. Reset choice mixes module params, PSP/PMFW revisions, APU flags, and XGMI topology, which is a high-regression area.
- Study notes: pay attention to how `adev->cg_flags`, `adev->pg_flags`, and `adev->external_rev_id` are assigned per GC IP version; that is the central hardware capability matrix. The allowed register read list is also security-relevant because it constrains debug register access.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15.h`
- Purpose: public declarations and lightweight data-model header for the soc15 support layer.
- Important symbols/configuration: `struct soc15_reg_golden`, `struct soc15_reg_rlcg`, `struct soc15_reg`, `struct soc15_reg_entry`, `struct soc15_allowed_register_entry`, `struct soc15_ras_field_entry`, plus helper macros like `SOC15_REG_ENTRY`, `SOC15_REG_GOLDEN_VALUE`, `SOC15_REG_ENTRY_OFFSET`.
- Dependencies: includes NBIO family headers and `amdgpu_reg_state.h`; assumes `adev->reg_offset[...]` layout used by the macros.
- Integration role: provides the common register-descriptor types used by register programming, safe-read allowlists, RAS decoding, and reg-state dumping across soc15/soc21/soc24 code.
- Risks: macro APIs depend on the calling scope having `adev`; misuse can silently compute wrong register offsets. The overloaded `instance` naming in `soc15_reg_entry` vs `inst` elsewhere is easy to confuse.
- Study notes: `SOC15_REG_ENTRY` and `SOC15_REG_ENTRY_OFFSET[_INST]` are the bridge between generated register constants and runtime MMIO base tables.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15_common.h`
- Purpose: core register access macro layer for soc15-style IP blocks, including normal MMIO, RLC-mediated access, SR-IOV indirection, offset helpers, and SMN/ext addressing.
- Important symbols/configuration: `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_RLC`, `WREG32_SOC15_RLC_SHADOW`, `RREG32_SOC15_EXT`, `WREG32_SOC15_EXT`, `GET_INST`, `GET_MASK`.
- Dependencies: relies on `adev->reg_offset`, `adev->ip_map`, SR-IOV helpers like `amdgpu_sriov_rreg/wreg`, and PCIe-ext accessors. Generated register headers provide the `*_BASE_IDX` and register tokens these macros consume.
- Integration role: this header is the ABI glue that makes all later SoC files mostly register-name based instead of raw-address based.
- Risks: macros are side-effect-heavy and assume a specific lexical environment; debugging bad accesses is difficult. The RLC/SR-IOV conditional paths mean the same call site may hit different transport mechanisms depending on runtime virtualization state.
- Study notes: distinguish raw `RREG32/WREG32` from `*_SOC15*` helpers; the latter are what preserve IP-instance/segment abstraction and virtualization behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15d.h`
- Purpose: packet-format header for GFX9 command processor PM4/packet3 encoding and some video-engine command opcodes.
- Important symbols/configuration: packet type macros (`PACKET0`, `PACKET2`, `PACKET3`, `PACKETJ`), large opcode catalog (`PACKET3_WRITE_DATA`, `PACKET3_WAIT_REG_MEM`, `PACKET3_INDIRECT_BUFFER`, `PACKET3_RELEASE_MEM`, etc.), field encoders, plus `VCE_CMD_*` and `HEVC_ENC_CMD_*`.
- Dependencies: depends on register/field helper macros like `REG_SET`; otherwise mostly standalone constant definitions.
- Integration role: shared binary-tooling surface for ring emission code, IB construction, firmware command streams, and low-level scheduler/GFX/MM submission logic elsewhere in the driver.
- Risks: this is protocol-defining code; wrong bit packing produces GPU hangs rather than compile failures. Header contains architecture-specific semantic comments, so porting to other IP generations requires care.
- Study notes: treat this file as an ISA-like reference. The `_MASK/_SHIFT`-style encoders document exact wire layout and are useful when decoding dumps or firmware IBs.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc21.c`
- Purpose: common SoC support for SOC21/GFX11 devices, analogous to `soc15.c` but simplified for newer hardware families and newer VCN layouts.
- Important symbols/configuration: `soc21_query_video_codecs`, `soc21_asic_reset_method`, `soc21_init_doorbell_index`, `soc21_update_umd_stable_pstate`, `soc21_common_early_init`, `soc21_common_late_init`, and `soc21_common_ip_block`.
- Dependencies: uses `soc15.h` and `soc15_common.h` macro infrastructure, generated GFX11/MP13 headers, `mxgpu_nv` SR-IOV mailbox helpers, and device function tables for NBIO/HDP/LSDMA.
- Integration role: selects ASIC funcs and feature flags by GC IP version, initializes register accessors, configures doorbell numbering, exposes video codec capability variants including SR-IOV-host-updatable tables, and wires common hw/suspend/resume operations.
- Risks: many decisions depend on harvest config and SR-IOV AV1 support; exposing the wrong codec table is easy. Reset policy is hard-coded by MP1 version and does not support PCI reset selection in the override gate even though `soc21_asic_reset` handles it.
- Study notes: compared with soc15, this file removes some legacy helpers and shifts more policy into newer IP blocks. The mutable SR-IOV codec arrays are notable because the host can rewrite guest-visible capabilities in `late_init`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc21.h`
- Purpose: minimal public interface for SOC21 common support.
- Important symbols/configuration: `soc21_common_ip_block` declaration and `soc21_grbm_select`.
- Dependencies: depends on `struct amdgpu_device` and the common IP-block registration model defined elsewhere.
- Integration role: allows other GFX11-era modules to reference SOC21 common init and GRBM queue/pipe selection.
- Risks: tiny header, but `soc21_grbm_select` bakes a 4-argument API unlike soc15/soc_v1_0 XCC-aware variants; callers must use the right family-specific helper.
- Study notes: useful mostly for cross-file linkage, not behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc24.c`
- Purpose: common SoC support for SOC24/GFX12.0 devices, structurally close to SOC21 with updated IP versions and a narrower feature set.
- Important symbols/configuration: `soc24_query_video_codecs`, `soc24_asic_reset_method`, `soc24_need_reset_on_init`, `soc24_init_doorbell_index`, `soc24_update_umd_stable_pstate`, `soc24_common_early_init`, and `soc24_common_ip_block`.
- Dependencies: generated GFX12/MP14 headers, `soc15_common.h` register macros, NBIO/HDP/DF/LSDMA function tables, `mxgpu_nv` mailbox helpers.
- Integration role: sets ASIC funcs, assigns CG/PG flags by GC IP version, exposes VCN 5.0.0 decode/encode capabilities, initializes doorbells and common MMIO/doorbell lifecycle, and hooks simple reset logic.
- Risks: `soc24_get_pcie_replay_count` is a dummy zero-return implementation, so telemetry consumers may get misleading data. No `read_disabled_bios` hook is provided in `soc24_asic_funcs`, unlike older families. ASPM programming skips APUs explicitly, which is a family-specific policy difference.
- Study notes: compare this against soc21 to see how new generations reuse the same scaffolding with mostly version tables and small policy changes.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc24.h`
- Purpose: minimal declarations for SOC24 common support.
- Important symbols/configuration: `soc24_common_ip_block`, `soc24_grbm_select`.
- Dependencies: same public dependency pattern as `soc21.h`.
- Integration role: exposes the family-common IP block and GRBM selector to other source files.
- Risks: API surface is tiny; the main hazard is mixing this family’s selector with the wrong register definitions.
- Study notes: header is intentionally thin because almost all policy lives in `soc24.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c`
- Purpose: next-generation SoC common layer for GC 12.1 / MP 15.0.8 hardware, adding compute partition/XCP management on top of the usual ASIC func and doorbell setup.
- Important symbols/configuration: `soc_v1_0_query_video_codecs`, `soc_v1_0_doorbell_index_init`, `soc_v1_0_encode_ext_smn_addressing`, `soc_v1_0_asic_reset_method`, `soc_v1_0_common_early_init`, `soc_v1_0_common_ip_block`, `soc_v1_0_xcp_funcs`, `soc_v1_0_switch_partition_mode`, `soc_v1_0_init_soc_config`, and register-normalization helpers.
- Dependencies: builds on soc15 macro infrastructure, IMU/GFX/SDMA/XCP managers, `gfxhub_v12_1`, `gfx_v12_1`, `sdma_v7_1`, KFD locking, ACPI NUMA helpers behind `HAVE_ACPI_DEV_GET_FIRST_MATCH_DEV`, and runtime masks like `adev->gfx.xcc_mask`.
- Integration role: besides standard ASIC registration, this file is the visible control plane for compute partitioning: it derives supported/available partition modes, switches partitions through IMU, maps per-XCP IP resources, computes memory affinity, normalizes XCC/MID register offsets, and initializes SoC-wide XCC/SDMA topology.
- Risks: reset support is intentionally narrow; unsupported override values fall through to “invalid reset method” and `-EOPNOTSUPP`. XCP mode math is topology-sensitive and easy to break when XCC/memory partition counts change. Several stubs remain minimal (`need_reset_on_init`, clock/power gating state getters/setters).
- Study notes: this is the most architecturally interesting file in the set. Follow the flow `soc_v1_0_init_soc_config` -> `soc_v1_0_xcp_mgr_init` -> `soc_v1_0_switch_partition_mode` to understand how hardware partitioning is surfaced to the driver.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc_v1_0.h`
- Purpose: public interface for soc_v1_0 common support and XCC/MID register normalization helpers.
- Important symbols/configuration: `soc_v1_0_common_ip_block`, `soc_v1_0_grbm_select`, `soc_v1_0_init_soc_config`, `soc_v1_0_normalize_xcc_reg_range`, `soc_v1_0_mid1_reg_range`, `soc_v1_0_normalize_xcc_reg_offset`, `soc_v1_0_normalize_reg_offset`, `soc_v1_0_encode_ext_smn_addressing`.
- Dependencies: consumed by family-specific GFX/SDMA/SoC code that needs partition-aware register handling.
- Integration role: advertises the helpers needed to translate globally encoded register addresses into local XCC/MID offsets and to initialize multi-die SoC topology.
- Risks: the normalization helpers embody addressing assumptions from `soc_v1_0.c`; any hardware layout change requires synchronized updates here and in callers.
- Study notes: this header signals that soc_v1_0 is not just another init file; it exposes reusable topology/address-space logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_rap_if.h`
- Purpose: TA shared-memory protocol definition for RAP validation.
- Important symbols/configuration: `RSP_ID_MASK`, `RSP_ID()`, enums `ta_rap_status`, `ta_rap_cmd`, `ta_rap_validation_method`, and `struct ta_rap_shared_memory`.
- Dependencies: none beyond fixed-width integer types; this is a wire-format header.
- Integration role: defines the exact host/TA ABI for RAP initialize/validate exchanges, including command ID, validation method, status, and output counters.
- Risks: extremely ABI-sensitive. Reserved padding suggests forward compatibility, but changing sizes/order would break TA communication.
- Study notes: note that status values start at `1`, unlike some other TA protocols in this tree.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_ras_if.h`
- Purpose: TA ABI for RAS management, error injection, block queries, and address translation.
- Important symbols/configuration: `RAS_TA_HOST_IF_VER`, `enum ras_command`, `enum ta_ras_status`, `enum ta_ras_block`, `enum ta_ras_error_type`, `enum ta_ras_address_type`, `struct ta_ras_init_flags`, `struct ta_ras_query_address_input/output`, and `struct ta_ras_shared_memory`.
- Dependencies: standalone wire-format definitions, but clearly paired with PSP/TA RAS code elsewhere.
- Integration role: provides the binary contract for enabling/disabling RAS, injecting errors, and converting MCA<->physical addresses across many hardware blocks.
- Risks: large unions with fixed `reserve_pad[256]` make layout stable but easy to misuse if host/TA versions diverge. Enum values are protocol constants, not arbitrary software enums.
- Study notes: `ta_ras_init_flags` captures topology-sensitive state like `xcc_mask`, `active_umc_mask`, and `nps_mode`; that makes this header relevant to partitioned and multi-die devices.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_secureDisplay_if.h`
- Purpose: TA ABI for secure-display validation and ROI/CRC delivery over I2C.
- Important symbols/configuration: enums `ta_securedisplay_command`, `ta_securedisplay_status`, `ta_securedisplay_phy_ID`, `ta_securedisplay_buffer_size`; unions `ta_securedisplay_cmd_input/output`; and `struct ta_securedisplay_cmd`.
- Dependencies: standalone binary interface header.
- Integration role: defines command IDs and exact buffer layouts for query-TA and send-ROI-CRC operations, including V2 multi-ROI support.
- Risks: buffer sizing is part of the ABI (`15` and `16` byte payloads). Comments indicate the command is used for validation-only flows, so production callers need to respect those assumptions.
- Study notes: unlike other TA headers, this one does not use `resp_id`; the structure is a more compact command/status model.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_xgmi_if.h`
- Purpose: TA ABI for XGMI topology/session management.
- Important symbols/configuration: `enum ta_command_xgmi`, `enum ta_xgmi_status`, `enum ta_xgmi_assigned_sdma_engine`, node/link structs, extended peer-link structs with port-number arrays, and `struct ta_xgmi_shared_memory`.
- Dependencies: standalone protocol header; interoperates with XGMI management logic elsewhere.
- Integration role: defines how the driver asks the TA to initialize topology, query node/hive IDs, fetch/set topology tables, and retrieve peer-link counts or detailed port mappings.
- Risks: topology arrays are fixed-size (`64` nodes, `8` ports), so host code must manage truncation/continuation via `flag_extend_link_record`. Capability negotiation for port-number support is packed into `caps_flag`.
- Study notes: the existence of both `GET_PEER_LINKS` and `GET_EXTEND_PEER_LINKS` shows protocol evolution without breaking older TA implementations.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_ih.c`
- Purpose: interrupt-handler ring implementation for Tonga/VI (`IH` IP block version 3.0).
- Important symbols/configuration: `tonga_ih_irq_init`, `tonga_ih_enable_interrupts`, `tonga_ih_disable_interrupts`, `tonga_ih_get_wptr`, `tonga_ih_decode_iv`, `tonga_ih_set_rptr`, soft-reset helpers, `tonga_ih_ip_funcs`, and `tonga_ih_funcs`.
- Dependencies: uses `amdgpu_irq_*` and `amdgpu_ih_ring_*` infrastructure plus VI-era OSS/BIF register headers. Relies on doorbell support and writeback memory in `adev->irq.ih`.
- Integration role: owns IH ring allocation, MMIO programming, overflow recovery, vector decoding, suspend/resume handling, and SRBM soft-reset detection for this GPU family.
- Risks: overflow handling intentionally skips ahead to `(wptr + 16)`, which is a recovery heuristic and may drop events. Decode logic assumes a fixed 4-DW legacy IV format. Clock/power gating hooks are no-ops, so power tuning is delegated elsewhere or unsupported here.
- Study notes: this file is a good reference for the older interrupt-ring model before newer SOC common layers took over more shared infrastructure.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_ih.h`
- Purpose: public declaration of the Tonga IH IP block descriptor.
- Important symbols/configuration: `tonga_ih_ip_block`.
- Dependencies: used by device IP-block registration code.
- Integration role: lets the rest of the driver attach the VI interrupt handler block during ASIC setup.
- Risks: none beyond ordinary linkage; behavior is entirely in `tonga_ih.c`.
- Study notes: purely a registration header.
