## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c`
- Purpose: version-specific `amdgpu_nbio_funcs`/RAS backend for NBIF v6.3.1, handling HDP remap, rev/mem queries, doorbell routing, IH setup, ASPM, and MMIO remap policy.
- Important symbols: `nbif_v6_3_1_funcs`, `nbif_v6_3_1_hdp_flush_reg`, `nbif_v6_3_1_ras`; special-case register aliases for `IP_VERSION(7, 11, 4)`; doorbell helpers for SDMA/VCN/GC/IH; `program_aspm()` and `program_ltr()`; RAS IRQ plumbing via `NBIF_7_4__SRCID__ERREVENT_ATHUB_INTERRUPT`.
- Dependencies/integration: depends on `amdgpu.h`, `soc15` register macros, generated `nbif/pcie` offset+mask headers, KFD MMIO remap constants, PCIe capability helpers, and `amdgpu_irq_add_id`/`amdgpu_ras_global_ras_isr`; it is selected by higher-level ASIC init code through `adev->nbio.funcs`.
- Risks/study notes: clock-gating/light-sleep state functions are empty stubs; many hard-coded doorbell values/AWIDs are hardware-contract sensitive; behavior branches on exact IP version and different register banks, so register/header mismatches would be easy regressions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.h`
- Purpose: declaration surface for the NBIF v6.3.1 implementation.
- Important symbols: externs for `nbif_v6_3_1_hdp_flush_reg`, `nbif_v6_3_1_funcs`, `nbif_v6_3_1_ras`.
- Dependencies/integration: includes `soc15_common.h` for shared NBIO/NBIO-RAS types; consumed by ASIC family code that selects this backend.
- Risks/study notes: header is thin and stable; correctness depends entirely on matching struct definitions in shared headers and the C file exports.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`
- Purpose: older Navi-era NBIO v2.3 backend implementing register remap, doorbells, interrupt setup, clock/power-saving toggles, ASPM/LTR programming, and a few PCIe workarounds.
- Important symbols: `nbio_v2_3_funcs`, `nbio_v2_3_hdp_flush_reg`; notable helpers include `enable_aspm()`, `program_aspm()`, `apply_lc_spc_mode_wa()`, `apply_l1_link_width_reconfig_wa()`, and `clear_doorbell_interrupt()`.
- Dependencies/integration: uses `smn*` sideband register constants, `linux/device.h`/`pci.h`, KFD remap constants, PCIe config helpers, and `adev->cg_flags` feature gating; higher layers call these via `adev->nbio.funcs`.
- Risks/study notes: several flows are ASIC- or SR-IOV-specific; the code mixes SOC15 MMIO and PCIE sideband accesses; workarounds are silently conditional on chip IDs and link width, so porting to nearby IPs needs careful auditing.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.h`
- Purpose: exports the NBIO v2.3 flush table and function table.
- Important symbols: `nbio_v2_3_hdp_flush_reg`, `nbio_v2_3_funcs`.
- Dependencies/integration: only depends on `soc15_common.h`; included by family glue such as Navi common code.
- Risks/study notes: no RAS extern here, matching the implementation scope.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- Purpose: NBIO v4.3 backend for newer SOC15 hardware, largely mirroring later NBIF layout with register-based doorbell port programming and optional RAS support.
- Important symbols: `nbio_v4_3_funcs`, `nbio_v4_3_sriov_funcs`, `nbio_v4_3_hdp_flush_reg`, `nbio_v4_3_ras`; SR-IOV doorbell helpers are present but intentionally empty; RAS err-event ATHUB IRQ setup is implemented.
- Dependencies/integration: depends on generated offset/mask headers, KFD remap constants, `irqsrcs_nbif_7_4.h`, PCIe capability code under `CONFIG_PCIEASPM`, and generic IRQ/RAS registration helpers.
- Risks/study notes: SR-IOV function table wires several no-op doorbell functions, so virtualization behavior must be supplied elsewhere; medium-grain light sleep has a “TODO”; RAS register-field naming is slightly inconsistent (`BIF_DOORBELL_INT_CNTL` vs `BIF_BX0_BIF_DOORBELL_INT_CNTL`) and worth extra scrutiny.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.h`
- Purpose: declaration header for bare-metal/SR-IOV NBIO v4.3 backends and RAS hooks.
- Important symbols: `nbio_v4_3_hdp_flush_reg`, `nbio_v4_3_funcs`, `nbio_v4_3_sriov_funcs`, `nbio_v4_3_ras`.
- Dependencies/integration: shared `soc15_common.h` types only.
- Risks/study notes: interface breadth shows this generation splits bare-metal and SR-IOV policies explicitly.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`
- Purpose: Vega-era NBIO v6.1 implementation for memory access enablement, SDMA/IH doorbells, clock gating, ASPM/LTR, PCIe init, and MMIO remap.
- Important symbols: `nbio_v6_1_funcs`, `nbio_v6_1_hdp_flush_reg`; uses `smn*` constants plus sideband register field defines copied locally for ASPM/LTR.
- Dependencies/integration: generated `nbio_6_1_*` headers, KFD ioctl constants, `vega10_enum.h`, and PCIe sideband accessors; exposed via the function table only.
- Risks/study notes: no VCN doorbell helper in this generation; several register masks/shifts are locally redefined instead of coming from generated headers, which is easy to desynchronize.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.h`
- Purpose: extern declarations for NBIO v6.1.
- Important symbols: `nbio_v6_1_hdp_flush_reg`, `nbio_v6_1_funcs`.
- Dependencies/integration: simple `soc15_common.h` include.
- Risks/study notes: narrow interface, no explicit RAS support.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`
- Purpose: NBIO v7.0 backend adding SYSHUB indirect clock-gating control on top of standard doorbell/HDP/IH/remap operations.
- Important symbols: `nbio_v7_0_funcs`, `nbio_v7_0_hdp_flush_reg`; `nbio_7_0_read_syshub_ind_mmr()`/`write_syshub_ind_mmr()` are the distinctive pieces; selfring doorbell aperture helper is empty.
- Dependencies/integration: relies on generated `nbio_7_0_*` and `vega10_enum.h`, KFD constants, and sideband PCIE accessors; higher layers depend on the function table for all NBIO interactions.
- Risks/study notes: `get_clockgating_state()` checks `smnCPM_CONTROL` while enabling MGCG via `smnNBIF_MGCG_CTRL_LCLK` plus SYSHUB registers, so reported state may not fully reflect what `update_medium_grain_clock_gating()` changes; selfring aperture support is absent.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.h`
- Purpose: declaration header for NBIO v7.0.
- Important symbols: `nbio_v7_0_hdp_flush_reg`, `nbio_v7_0_funcs`.
- Dependencies/integration: shared type import via `soc15_common.h`.
- Risks/study notes: no extra hooks beyond the base function table.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`
- Purpose: NBIO v7.11 backend for later hardware with PF1/BX1 register banks, PCIE-port doorbell programming, VPE support, and split index/data accessors for both NBIO and PCIe port space.
- Important symbols: `nbio_v7_11_funcs`, `nbio_v7_11_hdp_flush_reg`; notable helpers are `vpe_doorbell_range()`, `get_pcie_port_index_offset()`, `get_pcie_port_data_offset()`, and generation-specific clock-gating/light-sleep register programming.
- Dependencies/integration: generated `nbio_7_11_0_*` headers, KFD remap constants, PCIE-port access macros, and `amdgpu_ip_version()` checks in init.
- Risks/study notes: header declares `nbio_v7_11_ras_funcs`, but this file does not define RAS logic; VCN/SDMA doorbells ignore `instance` for SDMA and only distinguish 0/1 for media blocks, matching visible hardware assumptions but worth validating against engine topology.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.h`
- Purpose: exports NBIO v7.11 function and flush tables, plus a RAS-function extern.
- Important symbols: `nbio_v7_11_hdp_flush_reg`, `nbio_v7_11_funcs`, `nbio_v7_11_ras_funcs`.
- Dependencies/integration: `soc15_common.h`.
- Risks/study notes: the visible implementation set here is incomplete relative to the header because no `nbio_v7_11_ras_funcs` definition appears in this prompt subset.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`
- Purpose: NBIO v7.2 family backend with multiple sub-generation branches (`7.2.1/7.3.0/7.5.0/7.5.1`) for rev-ID, FB enable, light-sleep, and init-register differences.
- Important symbols: `nbio_v7_2_funcs`, `nbio_v7_2_hdp_flush_reg`; prominent helpers are `get_pcie_port_*_offset()`, per-IP light-sleep programming, and init logic that switches between `regPCIE_CONFIG_CNTL` and `regBIF1_PCIE_MST_CTRL_3`.
- Dependencies/integration: generated `nbio_7_2_0_*` headers, KFD constants, PCIE-port access macros, and explicit local register aliases for Yellow Carp–style variants.
- Risks/study notes: this file is heavily branchy on exact IP version, so adjacent ASIC enablement is fragile; only one VCN/SDMA register is programmed regardless of `instance`, implying external topology assumptions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.h`
- Purpose: declaration header for NBIO v7.2 family support.
- Important symbols: `nbio_v7_2_hdp_flush_reg`, `nbio_v7_2_funcs`.
- Dependencies/integration: shared `soc15_common.h`.
- Risks/study notes: no RAS exports despite some nearby generations having them.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.c`
- Purpose: NBIO v7.4 backend with extensive Arcturus/Aldebaran special-casing, doorbells for many SDMA instances, ASPM/LTR, BACO fixup, and the richest visible NBIO RAS implementation in this subset.
- Important symbols: `nbio_v7_4_funcs`, `nbio_v7_4_hdp_flush_reg`, `nbio_v7_4_ras`, `nbio_v7_4_ras_hw_ops`; key RAS helpers include `query_ras_error_count()`, no-BIFring interrupt handlers, IRQ registration for controller and ATHUB error events, and `enable_doorbell_interrupt()`.
- Dependencies/integration: depends on `amdgpu_ras.h`, generated NBIO headers, `irqsrcs_nbif_7_4.h`, sideband `smn*` register access, and global RAS infrastructure (`amdgpu_ras_find_obj`, `amdgpu_ras_global_ras_isr`, `amdgpu_nbio_ras_late_init`).
- Risks/study notes: medium-grain clock gating is a TODO stub; many Aldebaran-only local register aliases compensate for incomplete headers; SDMA register spacing is irregular and encoded manually, making this file especially sensitive to copy/paste errors.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.h`
- Purpose: exports the v7.4 function table, flush masks, and RAS descriptor.
- Important symbols: `nbio_v7_4_hdp_flush_reg`, `nbio_v7_4_funcs`, `nbio_v7_4_ras`.
- Dependencies/integration: `soc15_common.h`.
- Risks/study notes: header surface matches the implementation’s broader RAS role.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`
- Purpose: NBIO v7.7 backend for later Navi-class parts, using PF0/BX1 style register banks and adding init-time `BIF0_PCIE_MST_CTRL_3` programming plus v7.7 clock/light-sleep control.
- Important symbols: `nbio_v7_7_funcs`, `nbio_v7_7_hdp_flush_reg`; includes PCIE-port index/data accessors and a simple `init_registers()` rev-specific strap update.
- Dependencies/integration: generated `nbio_7_7_0_*` headers, KFD constants, PCIE-port accessors, and `amdgpu_ip_version()` for the strap quirk.
- Risks/study notes: header advertises `nbio_v7_7_ras_funcs`, but no RAS implementation is visible here; like v7.2/v7.11, some helpers effectively assume a single SDMA/VCN register despite instance parameters.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.h`
- Purpose: declaration header for NBIO v7.7.
- Important symbols: `nbio_v7_7_hdp_flush_reg`, `nbio_v7_7_funcs`, `nbio_v7_7_ras_funcs`.
- Dependencies/integration: `soc15_common.h`.
- Risks/study notes: visible code subset does not include the declared RAS functions object.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c`
- Purpose: NBIO v7.9 backend for multi-AID/partition-capable GPUs, with complex per-AID doorbell routing, compute/memory partition queries, BACO cleanup, and RAS interrupt scaffolding.
- Important symbols: `nbio_v7_9_funcs`, `nbio_v7_9_hdp_flush_reg`, `nbio_v7_9_ras`; special helpers include `get_compute_partition_mode()`, `get_memory_partition_mode()`, `is_nps_switch_requested()`, multi-instance `sdma_doorbell_range()`, and `init_registers()` programming `XCC_DOORBELL_FENCE`.
- Dependencies/integration: generated `nbio_7_9_0_*` headers, `amdgpu_ras.h`, `irqsrcs_nbif_7_4.h`, AID/XCC topology fields in `adev`, and global RAS IRQ registration.
- Risks/study notes: clock-gating/light-sleep/state-query functions and `query_ras_error_count()` are empty stubs; doorbell setup is dense and topology-dependent (`aid_id`, per-AID SDMA slot math, GC IP version affecting VCN range size); `get_memory_partition_mode()` returns `ffs(tmp)`, so callers must understand it is 1-based.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.h`
- Purpose: exports the v7.9 NBIO flush table, function table, and RAS descriptor.
- Important symbols: `nbio_v7_9_hdp_flush_reg`, `nbio_v7_9_funcs`, `nbio_v7_9_ras`.
- Dependencies/integration: `soc15_common.h`.
- Risks/study notes: this generation’s header surface signals partition/RAS responsibilities that are materially broader than earlier NBIO files.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nv.c`
- Purpose: Navi-family common ASIC glue: selects codec capability tables, defines register-access helpers, reset policy, ASPM plumbing, doorbell indices, clock/power-gating policy, and the `nv_common_ip_block` lifecycle hooks.
- Important symbols: `nv_common_ip_block`, `nv_asic_funcs`, `nv_query_video_codecs()`, `nv_common_early_init()/hw_init()/late_init()`, `nv_init_doorbell_index()`, `nv_asic_reset_method()`, `nv_common_set_clockgating_state()`, and large codec tables for Navi/Sienna Cichlid/Beige Goby/Yellow Carp including SR-IOV variants.
- Dependencies/integration: pulls in many IP headers (`nbio_v2_3`, `nbio_v7_2`, `gfx`, `sdma`, `vcn`, `jpeg`, `smuio`, `mxgpu_nv`), firmware/PCI/DRM APIs, and shared AMDGPU helpers; critically, it consumes `adev->nbio.funcs` from the versioned NBIO backends to program ASPM, doorbells, MMIO remap, and clock gating.
- Risks/study notes: feature flags and `external_rev_id` are hard-coded by exact `GC_HWIP` versions; clock-gating enablement only actively toggles NBIO/HDP/SMUIO for a narrow set of NBIO IP versions; several functions are TODO stubs (`read_disabled_bios`, UVD/VCE clock setters); SR-IOV paths override codec tables and some CG/PG behavior, so virtualization materially changes semantics.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nv.h`
- Purpose: public header for the Navi common block.
- Important symbols: `nv_common_ip_block`, `nv_grbm_select()`, `nv_set_virt_ops()`, `cyan_skillfish_reg_base_init()`.
- Dependencies/integration: includes `nbio_v2_3.h`, tying Navi common code to the shared NBIO interface types.
- Risks/study notes: the declaration of `cyan_skillfish_reg_base_init()` is visible here but its implementation is outside this prompt; otherwise this is straightforward glue for other compilation units.
