# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_offset.h

Source group: `group-001566-93dd693369e4`
Grouped report: `Docs/researches/groups/group-001566-93dd693369e4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_offset.h`

Purpose: register-offset definition header for AMD VCN/UVD 4.0.3 hardware blocks. It contains only preprocessor constants mapping symbolic register names to MMIO/indirect register offsets, grouped by hardware `addressBlock` and annotated with each block’s base address. This is low-level ABI-facing data for driver code that programs video decode, JPEG, memory interface, power-gating, scheduler, and RAS/error-reporting units.

Important symbols/configuration:
- `reg*` macros define direct register offsets plus matching `*_BASE_IDX` selectors, e.g. `regUVD_TOP_CTRL`, `regUVD_RB_BASE_LO`, `regJPEG_SYS_INT_EN`, `regMMSCH_CTL`.
- `ix*` macros define indirect register indices for context-indexed/indirect access paths, e.g. `ixUVD_CGC_MEM_CTRL`, `ixUVD_LMI_CRC0`.
- Blocks are explicitly partitioned by function:
  - `aid_uvd0_uvddec`: main UVD/VCN decode control, interrupts, ring buffers, scratch regs, resets, clock gating.
  - `aid_uvd0_ecpudec`: VCPU cache/noncache window configuration.
  - `aid_uvd0_uvd_mpcdec`, `uvd_rbcdec`: motion-prediction and ring-buffer controller registers.
  - `aid_uvd0_lmi_adpdec` and `aid_uvd0_slmi_adpdec`: memory-interface BARs, VMIDs, urgency/perf controls, scheduler memory windows.
  - `aid_uvd0_uvd_jpeg*`, `uvd_jrbc*`, `uvd_jmi*`: JPEG decode engines, JPEG ring buffers, JPEG memory-interface instances.
  - `aid_uvd0_uvd_pg_dec`: power-gating / DPG / status / feature / scratch / doorbell-adjacent control.
  - `aid_uvd0_mmsch_dec`: multimedia scheduler microcode, SRAM, VF/mailbox, GPU IOV state.
  - `aid_uvd0_vcn_edcc_dec`: corrected/uncorrected error status registers for VCN/JPEG/MMSCH.
- Repeated aliases share identical offsets within a block, especially CGC gate/control names for sub-units. That indicates one underlying register is exposed under multiple functional aliases.

Dependencies:
- Intended consumers are AMD DRM driver sources that include this header together with matching bitfield/mask headers for the same ASIC family/version.
- Correct use depends on the base MMIO address of each block, the `BASE_IDX` routing convention, and register access helpers elsewhere in the driver. This file alone does not provide read/write semantics or field layouts.

Integration role:
- Serves as the symbolic offset table that lets runtime code initialize firmware interfaces, configure ring buffers, set BAR addresses, route interrupts, manage VMIDs, control JPEG/UVD blocks, and query RAS/MMSCH state without hardcoding numeric offsets inline.
- Because it is version-specific (`vcn_4_0_3`), it is part of the hardware compatibility layer; adjacent code must choose this header only for matching IP revisions.

Risks:
- Offset headers are brittle ABI artifacts: using them with the wrong ASIC revision or wrong base block would silently program the wrong register.
- Many macros intentionally alias the same numeric offset; refactors that assume one-name-to-one-offset mapping could break generated tables or validation logic.
- `BASE_IDX` varies: most macros use `1`, while later JRBC/JMI instance blocks use `0`. Callers that ignore `BASE_IDX` may access the wrong aperture/path.
- The file gives no field definitions or access constraints, so misuse can happen if callers infer semantics from names alone.

Study notes:
- Read it as a hardware map, not executable logic.
- The most useful way to navigate is by block comment and base address; registers within each block correspond to coherent hardware submodules.
- Scratch, mailbox, ring buffer, BAR, VMID, interrupt, reset, and RAS naming patterns provide the main clues about runtime driver responsibilities.
- The `ixUVD_*` and `ixUVD_LMI_*` sections mark indirect register spaces that are likely accessed through separate index/data registers defined earlier in the file.
