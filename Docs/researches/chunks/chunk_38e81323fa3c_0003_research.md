# Chunk Research: chunk_38e81323fa3c_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`
Line range: 4948-7416

## Scope

This chunk is a generated AMD GC 9.4.3 register-offset header slice. It contains C preprocessor definitions only: symbolic register/indirect-index names and, for MMIO register definitions, paired `*_BASE_IDX` segment selectors. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts in the middle of the preceding `xcd0_gc_*` address block whose nearest visible base address before the chunk is `0x30000`. It begins at `regCP_NUM_PRIM_WRITTEN_COUNT0_HI 0x2009`, so the matching low half and the address block header are in the previous chunk. The chunk then covers multiple complete address blocks down to the first part of the `sqind` indirect SQ index block, ending at `ixSQ_WAVE_INST_DW0 0x001a`.

## APIs And Data Defined

The public API surface is the macro set itself. Consumers include this header and refer to names such as `regCP_PIPE_STATS_CONTROL`, `regRLC_CNTL`, `regCGTS_SM_CTRL_REG`, `regMC_VM_FB_SIZE_OFFSET_VF0`, or `ixSQ_WAVE_STATUS` rather than hard-coding register offsets.

This chunk contains 2,407 `#define` lines:

- 1,210 non-`BASE_IDX` register or indirect-index macros.
- 1,197 `*_BASE_IDX` macros.
- All visible `*_BASE_IDX` values are `1`.
- The 13 final `ixSQ_*` indirect-index macros do not have `*_BASE_IDX` partners in this chunk, matching the convention for SQ indexed register names.

Major visible register groups are:

- Continuation of command processor and graphics pipeline registers, from `regCP_NUM_PRIM_WRITTEN_COUNT0_HI` through `regSPI_WAVE_LIMIT_CNTL`. This includes CP primitive/stat counters, stream-out controls, scratch registers, append/atomic/GDS preop state, semaphore and wait addresses, DMA controls, draw/dispatch counters, VGT/PA/SPI/SQ/DB/CB/TC/GDS state, and wave/resource limits.
- `xcd0_gc_gccanedec` at base address `0x33d00`: CANE error status and CE error status low/high registers.
- `xcd0_gc_perfddec` at base address `0x34000`: performance counter result registers, from `regCPG_PERFCOUNTER1_LO` through `regRMI_PERFCOUNTER3_HI`, spanning CPG/CPC/CPF/CP, GDS, RLC, PA, VGT, SQ, SPI, SX, TA, TD, TCP, TCC, TCA, DB, CB, ATC, MC, EA/GC, WD, IA, and RMI-style counter result families.
- UTC L2 counter result blocks at base addresses `0x35400`, `0x35408`, and `0x35448`: ATC L2, VM L2, and L2TLB performance counter low/high result registers.
- `xcd0_gc_perfsdec` at base address `0x36000`: performance counter select/control registers, from `regCPG_PERFCOUNTER1_SELECT` through `regRMI_PERF_COUNTER_CNTL`.
- UTC L2 performance-control blocks at base addresses `0x37500`, `0x37518`, and `0x37578`: ATC L2, VM L2, and L2TLB performance counter config/select/result-control registers.
- `xcd0_gc_gdflldec` at base address `0x3a000`: GDFLL EDC hysteresis control and status.
- `xcd0_gc_rlcpdec` at base address `0x3b000`: RLC control, status, firmware, save/restore, safe-mode, GPM, SRM, CP table, interrupt, debug, queue-manager, SMU message, and clock request registers.
- `xcd0_gc_pwrdec` at base address `0x3c000`: CGTS/CGTT/CGTX clock-gating and power-control registers across graphics, CPF/CPG/CPC, RLC, GDS, CPG, GRBM, SX, SQ, SPI, SC/PA, WD, IA, VGT, TA, TD, TCP, TCC, DB, CB, and TCPF blocks.
- `xcd0_gc_hypdec` at base address `0x3e000`: hypervisor/virtualization-facing CP microcode RAM access, GRBM and RLC VM control, IOV configuration, XCP state, VF enablement, interrupt delivery, queue manager, and SDMA busy/status registers.
- `xcd0_gc_utcl2_vmsharedhvdec` at base address `0x3ea00`: VF framebuffer size offsets, IOMMU controls, MARC base/relocation/length windows, PCIe ATS controls per VF, active function ID, and XGMI GPU IOV enablement.
- `xcd0_gc_pspdec` at base address `0x3f000`: PSP-facing CPG/CPC/CP debug/control, GRBM security/IOV/CAM aliases, and RLC firewall violation address.
- `sqind` at base address `0x0`: initial SQ indexed debug and wave-state selectors from `ixSQ_DEBUG_STS_LOCAL` through `ixSQ_WAVE_INST_DW0`.

One visible alias group maps multiple names to the same offset: `regCP_HYP_ME_UCODE_ADDR`, `regCP_ME_RAM_RADDR`, and `regCP_ME_RAM_WADDR` all use `0x5816`. The PSP block also exposes GRBM CAM aliases where `regGRBM_CAM_INDEX` and `regGRBM_HYP_CAM_INDEX` share `0x5e16`, and `regGRBM_CAM_DATA` and `regGRBM_HYP_CAM_DATA` share `0x5e17`.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants used by downstream AMDGPU code when it builds MMIO register tables or emits register accesses.

The typical consuming flow is:

1. A GC 9.4.3 source file includes this offset header and the matching shift/mask header.
2. Register-list macros paste a symbolic register token into `reg<name>` and often `reg<name>_BASE_IDX`.
3. Register access helpers combine the selected base segment with the offset constant.
4. Driver initialization, power management, performance counter, virtualization, queue, or debug code reads or writes the computed MMIO address.

The `ixSQ_*` names are a separate indirect-index API surface. They are not normal MMIO offsets with base indexes; they identify SQ indexed registers selected through SQ indirect access mechanisms defined outside this chunk.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes. Its constants are compile-time data used to locate hardware state.

State affected by consumers includes CP counters and fences, scratch and semaphore state, GDS atomics, stream-out and append paths, graphics pipeline stage counters, performance monitor selection/result state, RLC firmware and save/restore state, clock-gating controls, hypervisor/VF control state, VM/IOMMU/MARC/ATS state, PSP/security-visible GRBM state, and SQ wave debug state.

The `*_BASE_IDX` value is part of the address-calculation contract. In this chunk every visible base index is `1`, so an accidental change to `0` or another segment would redirect otherwise valid register offsets into a different address aperture.

## Dependencies

- This file depends on generated register-map conventions used throughout AMDGPU: `reg*` names for GC MMIO offsets, `reg*_BASE_IDX` names for base segment lookup, and `ix*` names for indirect indexed registers.
- Field semantics are not available in this offset header. They are supplied by the matching GC 9.4.3 shift/mask header and by hardware documentation or generator inputs outside this chunk.
- Absolute addresses require the SoC/IP base-address tables and macros used by AMDGPU register helpers. This chunk exposes offsets and segment indices, not final physical MMIO addresses by itself.
- Downstream users are expected in AMDGPU GC, RLC, CP, virtualization, performance counter, power-management, PSP/security, VM/IOMMU, and debug code paths.
- Adjacent chunks are required for syntactic and semantic completeness because this slice starts after a previous address-block header and ends before the full `sqind` indexed register list is complete.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. These generated constants are hardware ABI data; changing one value can silently target the wrong register.
- Offset and `*_BASE_IDX` pairs must remain synchronized. Most normal `reg*` definitions in this chunk have an immediately following `*_BASE_IDX` definition, while `ixSQ_*` definitions intentionally do not.
- The range starts mid-block and mid-counter family. Local validation must not treat the missing low half of `regCP_NUM_PRIM_WRITTEN_COUNT0_LO` or the missing block header as a defect in this chunk.
- Duplicate offsets can be intentional aliases. The visible CP/ME RAM and GRBM CAM/HYP CAM aliases should not be collapsed or flagged as errors without checking the generated register database.
- Repeated performance-counter families are regular but not interchangeable. Copying a select/control/result macro from CPG, CPC, CPF, RLC, SQ, TCC, RMI, or other blocks into the wrong family would usually compile while programming unrelated hardware.
- Virtualization and security-facing registers in `hypdec`, `vmsharedhvdec`, and `pspdec` are high-risk surfaces. Incorrect offsets could affect VF isolation, IOV status reporting, IOMMU/ATS behavior, firewall reporting, or secure/privileged debug access.
- Because this file is generated, manual edits risk diverging from the authoritative ASIC register specification and from the matching mask/shift header.

## Unresolved Cross-Chunk References

- The address-block header and earlier definitions for the opening CP/graphics section are before line 4948.
- The low half of the first visible primitive counter pair, `regCP_NUM_PRIM_WRITTEN_COUNT0_LO`, is outside this chunk.
- The rest of the `sqind` indirect SQ register list continues after line 7416, including the rest of wave instruction/debug/temporary-register indices.
- Bit masks, shifts, reset values, and field-level meanings are outside this offset chunk.
- Actual call sites that decide when these registers are read or written are outside this header, so behavioral sequencing cannot be proven from this chunk alone.
