## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vi.c`

- Purpose: VI-family ASIC glue for AMDGPU. It centralizes per-chip capability tables, indirect register accessors, reset and clock helpers, PCIe/ASPM setup, common IP-block lifecycle hooks, and per-ASIC IP block composition for Topaz/Tonga/Fiji/Polaris/Carrizo/Stoney/VEGAM.
- Important symbols: `vi_query_video_codecs` selects static encode/decode capability tables by `adev->asic_type`; `vi_pcie_rreg/wreg`, `vi_smc_rreg/wreg`, `cz_smc_*`, `vi_uvd_ctx_*`, `vi_didt_*`, `vi_gc_cac_*` install indirect register backends under `adev->reg.*`; `vi_asic_funcs` binds the family-wide callbacks used by core AMDGPU; `vi_common_ip_funcs`/`vi_common_ip_block` provide the common IP block entry points; `vi_set_ip_blocks` assembles the final hardware block list.
- Dependencies/config: heavy reliance on AMDGPU core (`amdgpu_device_*`, `amdgpu_dpm_*`, `amdgpu_atombios_*`, `amdgpu_ring_emit_wreg`, `amdgpu_sriov_vf`), register headers for GMC/GFX/SMU/UVD/VCE/DCE/BIF/OSS, PCI config access, and build-time feature gates such as `CONFIG_DRM_AMD_ACP` and `CONFIG_DRM_AMD_DC`.
- Integration role: this is the architectural switchboard for VI. Early init sets per-bus register accessors and power-gating flags, common HW init programs “golden” register sequences and ASPM/doorbells, and `vi_set_ip_blocks` decides which memory controller, IRQ, display, UVD/VCE, ACP, and virtualization blocks are attached for a given ASIC.
- Risks: many paths are hardware-stepping sensitive and encoded as switch statements plus magic constants; wrong `external_rev_id`/clock-gating flags can misprogram power features; reset and clock-change paths poll with timeouts and can silently fail into `-ETIMEDOUT`; the allowed-register whitelist in `vi_read_register` is security-relevant because it gates debug/user register reads.
- Study notes: track three clusters separately when reading: capability tables and static data, low-level register plumbing, and common-IP lifecycle. `vi_common_early_init` and `vi_set_ip_blocks` are the highest-value entry points for understanding how the family is wired into AMDGPU.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vi.h`

- Purpose: minimal public header for VI-family helpers exposed to other AMDGPU code.
- Important symbols: `VI_FLUSH_GPU_TLB_NUM_WREG` looks like a small family-specific constant; exported functions are `vi_srbm_select`, `vi_set_virt_ops`, `vi_set_ip_blocks`, and `legacy_doorbell_index_init`.
- Dependencies: requires `struct amdgpu_device`; actual implementations live in `vi.c`.
- Integration role: provides the narrow surface other blocks need to select SRBM register instances, install virtualization ops, populate IP blocks, and initialize doorbell indices.
- Risks/study: very small header, but its exported functions are central setup hooks; most behavior is hidden in `vi.c`, so this file is mainly a map of the externally consumed entry points.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vid.h`

- Purpose: VI-era hardware definition header containing register-instance offsets, PM4 packet encodings, VCE/HEVC command opcodes, and raster-config bitfield helpers.
- Important symbols: instance offsets such as `SDMA1_REGISTER_OFFSET`, `CRTC*`, `DIG*`, `AUD*`, `HPD*`; PM4 helpers `PACKET0`, `PACKET2`, `PACKET3`, `PACKET3_COMPUTE`, and the large set of `PACKET3_*` opcodes/field macros; `VCE_CMD_*` and `HEVC_ENC_CMD_*`; raster masks like `RB_MAP_PKR0_MASK`, `SE_PAIR_MAP_MASK`.
- Dependencies: macros assume surrounding AMDGPU infrastructure such as `REG_SET`; many values are ABI-like hardware encodings consumed by command submission and queue-management code.
- Integration role: this file is effectively part of the command processor ABI. KFD/AMDGPU queue, packet, and ring code can build binary PM4/VCE command streams from these definitions.
- Risks: dense magic-number bitfields are easy to misuse, and a wrong shift/mask produces malformed command packets rather than compile-time failures; the header is long-lived compatibility surface, so small changes can break firmware/hardware interpretation.
- Study notes: group the file mentally into three regions: instance offsets, PM4 packet language, and raster/VCE helpers. The PM4 macro block is the most important for command-stream research.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vpe_6_1_fw_if.h`

- Purpose: firmware-interface header for VPE 6.1 command construction. It defines VPE opcodes, subopcodes, and packed field macros for descriptor, plane-config, config, indirect, and poll commands.
- Important symbols: `enum VPE_CMD_OPCODE`; common header builder `VPE_CMD_HEADER`; command-specific builders like `VPE_DESC_CMD_HEADER`, `VPE_PLANE_CFG_CMD_HEADER`, `VPE_DIR_CFG_CMD_HEADER`, `VPE_IND_CFG_CMD_HEADER`; element-size enum `VPE_PLANE_CFG_ELEMENT_SIZE`; poll helpers `VPE_CMD_POLL_REGMEM_*`.
- Dependencies: pure macro/enum header with no code, but it is firmware-ABI relevant because users of these macros are expected to emit exact dword layouts understood by VPE firmware.
- Integration role: this is the encoding spec that higher-level VPE ring code would use to serialize commands into buffers sent to the VPE engine.
- Risks: field macros are correctness-critical; notably `VPE_PLANE_CFG_CMD_HEADER` uses `npd0` for both destination fields and ignores the `npd1` parameter, which looks like a visible encoding bug or at least a review hotspot. Mask naming is sometimes logical-width-based rather than shifted-mask-based, which invites misuse.
- Study notes: because this file is ABI-facing, review it as packet-format documentation. Cross-check every `_SHIFT`/`_MASK` pair and every builder macro before trusting generated command streams.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.c`

- Purpose: implementation of AMDGPU VPE 6.1 support, covering firmware loading, register layout setup, ring bring-up/teardown, collaborate mode, and trap IRQ handling.
- Important symbols: `vpe_v6_1_get_reg_offset` computes per-instance MMIO offsets; `vpe_v6_1_halt`, `vpe_v6_1_set_collaborate_mode`, and `vpe_v6_1_load_microcode` manage firmware state; `vpe_v6_1_ring_start` and `vpe_v_6_1_ring_stop` program/reset the hardware queue; `vpe_v6_1_set_trap_irq_state` and `vpe_v6_1_process_trap_irq` wire interrupts; `vpe_v6_1_set_regs` fills the `amdgpu_vpe` register map; `vpe_v6_1_set_funcs` publishes the function tables.
- Dependencies/config: depends on AMDGPU firmware loading, `amdgpu_vpe` core helpers, SOC21 IRQ IDs, VPE register offset/sh-mask headers, NBIO doorbell programming, PSP firmware-loading path, and `amdgpu_ip_version` special casing for `IP_VERSION(6, 1, 1)`.
- Integration role: this is the generation-specific backend behind generic VPE infrastructure. It binds `struct vpe_funcs`, installs trap IRQ callbacks, loads the correct firmware blob, and exposes the queue registers used by higher-level scheduling/fence code.
- Risks: there is duplicated version branching for `6.1.1` registers, so future stepping additions may be missed; ring bring-up assumes per-instance doorbell spacing of `+ i*4`; microcode loading has two execution models (PSP vs direct MMIO) with different state handling; failures during queue reset or ring test leave the scheduler path sensitive.
- Study notes: follow the control flow in this order: `vpe_v6_1_set_funcs` -> `set_regs/irq_init` -> `load_microcode` -> `ring_start`. The direct-load path is the most hardware-facing part of the file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.h`

- Purpose: thin declaration header for the VPE 6.1 backend.
- Important symbols: only `vpe_v6_1_set_funcs(struct amdgpu_vpe *vpe)`.
- Dependencies: includes `amdgpu_vpe.h`; implementation is in `vpe_v6_1.c`.
- Integration role: serves as the hook by which generic VPE initialization selects the 6.1 function table.
- Risks/study: no logic here; useful mainly as the public entry point for the backend.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/Kconfig`

- Purpose: Kconfig definitions for AMD KFD/HSA features.
- Important symbols/config: `HSA_AMD` enables the core HSA kernel driver and depends on `DRM_AMDGPU` plus 64-bit-capable architectures; `HSA_AMD_SVM` enables HMM-based shared virtual memory and defaults to `y`; `HSA_AMD_P2P` enables peer-to-peer GPU communication when `PCI_P2PDMA` is available.
- Dependencies: selects `HMM_MIRROR`, `MMU_NOTIFIER`, and for base HSA also `DRM_AMDGPU_USERPTR`; `HSA_AMD_SVM` further depends on `DEVICE_PRIVATE`.
- Integration role: this file controls whether the AMDKFD subtree is built with shared-memory and P2P support, and therefore gates both feature availability and object inclusion elsewhere.
- Risks: Kconfig defaults matter operationally; `HSA_AMD_SVM` defaulting on increases complexity and dependence on HMM/MMU notifier behavior, while P2P availability is deliberately limited by platform support.
- Study notes: treat this as the feature matrix for the KFD code under this manifest. The help text also hints at runtime behavior, especially the `amdgpu.noretry=0` note for page-fault-based memory management.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/Makefile`

- Purpose: build manifest for the AMDKFD subsystem.
- Important symbols/config: `AMDKFD_FILES` enumerates the object list, including core device/process/queue code, per-generation MQD/packet/device queue managers, interrupt processors, topology/debug code, and optional `kfd_debugfs.o`, `kfd_svm.o`, `kfd_migrate.o`.
- Dependencies: conditional additions are keyed off `CONFIG_DEBUG_FS` and `CONFIG_HSA_AMD_SVM`.
- Integration role: shows the compilation topology of KFD and which generation-specific sources exist (`*_cik`, `*_vi`, `*_v9`, `*_v10`, `*_v11`, `*_v12`, `*_v12_1`).
- Risks: build manifests are easy to drift from Kconfig expectations; missing an object here silently drops support paths. The file also reveals that VI still has dedicated KFD queue/packet management backends.
- Study notes: this is a good orientation file for subsystem boundaries and per-generation specialization before reading individual AMDKFD sources.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_event_interrupt.c`

- Purpose: CIK-era KFD interrupt classifier and deferred work handler.
- Important symbols: `cik_event_interrupt_isr` filters/patches IH entries; `cik_event_interrupt_wq` converts accepted interrupts into KFD event notifications or VM-fault handling; `event_interrupt_class_cik` publishes the ISR/workqueue pair. The Hawaii-specific workaround reconstructs VMID/PASID because hardware/firmware did not write them into the ring entry.
- Dependencies: uses KFD core (`kfd_signal_event_interrupt`, `kfd_signal_hw_exception_event`, `kfd_signal_vm_fault_event`, `kfd_lookup_process_by_pasid`, `kfd_evict_process_device`), KGD callbacks in `dev->kfd2kgd`, AMDKFD GPUVM fault extraction, and SMI fault accounting.
- Integration role: bridges raw IH ring entries into KFD process-level notifications. It is where VMID/PASID ownership checks happen before higher-level KFD event processing.
- Risks: PASID/VMID extraction is bit-packed and hardware-specific; ignoring `pasid == 0` avoids false ownership but can hide firmware issues; VM faults can trigger process eviction unless `amdgpu_no_queue_eviction_on_vm_fault` disables that path; the Hawaii patch path depends on callback correctness.
- Study notes: understand this file as a two-stage filter: ISR accepts only KFD-owned interrupts, then workqueue code performs expensive signaling/eviction. The Hawaii path is the standout generation quirk.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_int.h`

- Purpose: CIK interrupt entry layout and source ID definitions.
- Important symbols: `struct cik_ih_ring_entry` exposes `source_id`, `data`, `ring_id`, and `reserved`; source IDs include `CIK_INTSRC_CP_END_OF_PIPE`, `CIK_INTSRC_CP_BAD_OPCODE`, `CIK_INTSRC_SDMA_TRAP`, `CIK_INTSRC_SQ_INTERRUPT_MSG`, `CIK_INTSRC_GFX_PAGE_INV_FAULT`, and `CIK_INTSRC_GFX_MEM_PROT_FAULT`.
- Dependencies: used by KFD interrupt code to reinterpret raw IH ring dwords.
- Integration role: this is the local ABI definition between generic interrupt-buffer storage and CIK-specific event decoding.
- Risks/study: ring entry field packing is assumed, not validated. Any mismatch with real IH layout would corrupt VMID/PASID/source decoding across the interrupt path.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_regs.h`

- Purpose: register-field and queue-control macro definitions for CIK KFD programming.
- Important symbols: memory-base helpers (`PRIVATE_BASE`, `SHARED_BASE`, `PTR32`), MQD/queue flags (`DEFAULT_CP_HQD_PERSISTENT_STATE`, `MQD_CONTROL_PRIV_STATE_EN`, `IB_ATC_EN`, `PQ_ATC_EN`, `NO_UPDATE_RPTR`, `DOORBELL_OFFSET`, `DOORBELL_EN`, `PRIV_STATE`, `KMD_QUEUE`, `AQL_ENABLE`), scheduling helpers (`QUANTUM_*`, `RPTR_BLOCK_SIZE`, `MIN_AVAIL_SIZE`), and `GRBM_GFX_INDEX`.
- Dependencies: pure macro header, meant to be consumed by KFD queue/MQD setup code.
- Integration role: provides the bit-level programming vocabulary for constructing queue descriptors and hardware queue configuration on CIK.
- Risks: all semantics are encoded as raw shifts and constants, so call sites must compose them correctly; these macros are effectively part of the queue ABI between KFD and GPU hardware.
- Study notes: read it together with MQD and queue-manager code. The macros are short, but they define the assumptions KFD makes when programming queue state.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler.h`

- Purpose: embedded trap-handler binaries for multiple GPU generations, stored as `static const uint32_t` arrays such as `cwsr_trap_gfx8_hex`, `cwsr_trap_gfx9_hex`, `cwsr_trap_nv1x_hex`, `cwsr_trap_arcturus_hex`, `cwsr_trap_aldebaran_hex`, `cwsr_trap_gfx10_hex`, `cwsr_trap_gfx11_hex`, `cwsr_trap_gfx12_hex`, and stepping-specific variants like `gfx9_4_3`, `gfx9_5_0`, `gfx12_1_0`.
- Important symbols: the array names encode target GPU ISA/family; payloads are raw machine-code dwords rather than C logic.
- Dependencies: no functional code in this header, but it is tightly coupled to GPU ISA, trap semantics, and any code that uploads/selects the right handler blob elsewhere in KFD.
- Integration role: this is binary/firmware-adjacent content. It likely forms the actual trap/CWSR program image used at runtime, so it is ABI-critical despite being “just” a header.
- Risks: extremely opaque review surface; correctness, security, and compatibility depend on exact dword contents; generation misselection would be catastrophic; even formatting changes can be risky if consumers assume exact lengths/order.
- Study notes: treat this file as a table of prebuilt binaries, not source-level logic. The main research value is mapping which GPU families have distinct trap-handler payloads and recognizing that KFD ships these handlers inline rather than generating them from visible source here.
