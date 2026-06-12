# Chunk Research: chunk_26415fa2cdb7_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`
Line range: 2483-3651

## Scope

This chunk is the final slice of the generated NBIO 6.1 register-offset header. It starts mid-address-block with the base-index companion for `mmBIF_BACO_EXIT_TIME0`, continues through NBIF/BIF, GDC, RCC MSI-X, SR-IOV PF/VF register-map definitions, and ends with the closing `#endif` after the visible SYSHUB indirect register offsets.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. The visible API is a set of `#define` constants that consumers pass to NBIO/SOC15 register-address helpers.

## APIs And Data Defined

- The chunk contains 1,012 visible `#define` directives: 535 offset or indirect-address macros and 477 `*_BASE_IDX` macros.
- `mm...` macros define NBIO MMIO register offsets, usually paired with `mm..._BASE_IDX` values that select the NBIO base segment. Visible base indexes are mostly `2`, with `0` for VF indirect MM index/data registers and `3` for RCC MSI-X table/PBA registers.
- `ixSYSHUB_MMREG_IND_...` macros define indirect SYSHUB register addresses and do not have `*_BASE_IDX` companions in this chunk.
- The chunk begins with the tail of the preceding NBIF/BIF block: BACO exit timers, memory type control, SMU/BIF VDDGFX status and aperture lower/upper pairs, global doorbell aperture registers, HDP remap flush controls, BIF ring-buffer registers, mailbox index, GPU IOV config sizes, and BIF pad controls.
- `nbio_nbif_bif_bx_pf_BIFPFVFDEC1` defines PF0 BIF status, atomic error log, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done, BIF transaction pending, mailbox transmit/receive buffers, mailbox control, mailbox interrupt control, and VM/HV mailbox offsets.
- `nbio_nbif_gdc_GDCDEC[14976..15487]` defines GDC/SHUB controls and doorbell ranges for SDMA0, SDMA1, IH, MMSCH0, plus doorbell fence and S2A misc control.
- `nbio_nbif_rcc_pf_0_BIFDEC2` defines RCC PF0 GFX MSI-X vector 0-2 address/data/control registers and the MSI-X pending-bit array.
- VF0 through VF15 repeat two register-map shapes: `SYSPFVFDEC` exposes `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`; `BIFPFVFDEC1` exposes the same BIF status, doorbell self-ring, HDP flush/coherency, transaction-pending, and mailbox register set as the PF-facing block, with the VF number encoded in the macro name.
- `syshub_mmreg_ind_syshubind` defines indirect SYSHUB SOCCLK/SHUBCLK controls, DMA/HST client QoS and client-limit controls, clock-gating and idle/timer/scratch registers, plus NIC400 fabric function-modifier offsets.

## Control Flow

There is no runtime control flow in this header chunk. Control flow is affected indirectly when driver code expands these constants into register addresses.

The typical consuming flow is:

1. NBIO, power-management, PSP, or SR-IOV code includes `nbio_6_1_offset.h` and the matching `nbio_6_1_sh_mask.h`.
2. A macro such as `SOC15_REG_OFFSET(NBIO, 0, mmREGISTER)` combines `mmREGISTER_BASE_IDX` with `mmREGISTER` through the device's `adev->reg_offset` table.
3. The computed offset is passed to MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_NO_KIQ`, or `WREG32_NO_KIQ`.
4. The companion mask/shift header supplies field-level access through helpers such as `REG_SET_FIELD` and `WREG32_FIELD15`.

Visible consumers include `amdgpu/nbio_v6_1.c`, which uses these definitions for HDP remap, SDMA/IH doorbell ranges, PF self-ring doorbell aperture programming, interrupt setup, and VF0 HDP flush remap selection. `amdgpu/mxgpu_ai.c` uses the PF mailbox macros for SR-IOV mailbox messaging, ACK IRQ enablement, and reset/access handshakes.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time address data for NBIO 6.1 hardware state.
- Hardware state reached by consumers includes BACO exit timing, VDDGFX aperture/status registers, doorbell apertures and ranges, HDP coherency/flush paths, BIF ring-buffer and transaction-pending state, PF/VF mailboxes, MSI-X state, GDC/SHUB controls, and SYSHUB/NIC400 fabric controls.
- Repeated PF/VF mailbox and HDP flush definitions are part of the SR-IOV ABI between PF, VF, and host/guest mailbox code. Incorrect offsets can break guest access arbitration, FLR/reset notification, or host/VF message exchange.
- The `*_BASE_IDX` values are part of the address contract. A correct numeric offset paired with the wrong base index can still address the wrong MMIO segment.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes this header with `nbio_6_1_default.h`, `nbio_6_1_sh_mask.h`, and `nbio_6_1_smn.h` for NBIO 6.1 register programming.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c` includes this header and the matching mask header for SR-IOV mailbox access on AI-era GPUs.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v3_1.c`, `pm/powerplay/hwmgr/vega10_inc.h`, and `pm/powerplay/hwmgr/vega12_inc.h` also include this offset header.
- Field semantics depend on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`; this chunk only defines offsets and base selectors.
- Reset/default-value comparisons depend on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`, which contains matching default macros for the PF/VF register families.
- Absolute address construction depends on SOC15 infrastructure, especially `SOC15_REG_OFFSET` in `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, and on the device-specific NBIO base-offset table.

## Risks And Invariants

- Numeric fidelity is the central invariant. These generated values are hardware register contracts; changing one offset or base index can silently redirect MMIO while preserving compilation.
- Token-pasting and register helper macros require exact macro names. Prefixes such as `mmBIF_BX_DEV0_EPF0_VF<n>_...`, suffixes such as `_BASE_IDX`, and instance numbers are part of the API.
- This requested range starts with `mmBIF_BACO_EXIT_TIME0_BASE_IDX` without the matching offset macro, which appears just before the chunk. A chunk-local pair checker must treat that as an expected cross-chunk continuation.
- `ixSYSHUB_MMREG_IND_...` symbols intentionally lack `*_BASE_IDX` companions because they are indirect register addresses, not normal SOC15 `mm` offsets.
- PF0 and VF0-VF15 BIFPFVFDEC1 blocks repeat identical offset values under different symbolic names. Duplicate offsets are expected aliases across functions/virtual functions, not automatic errors.
- `nbio_nbif_rcc_dev0_epf0_vf0_BIFPFVFDEC1` appears as an address-block comment with no local macros before the BIF VF0 block. Validators should not assume every address-block comment introduces definitions in the same chunk.
- Doorbell range and mailbox registers have synchronization-sensitive consumers. Wrong offsets or masks can affect interrupt delivery, queue doorbells, host/VF messaging, and reset paths.
- The header closes at line 3651. Any merged report should account for earlier chunks that opened the include guard and defined the preceding NBIO blocks.

## Unresolved Cross-Chunk References

- The matching `mmBIF_BACO_EXIT_TIME0` offset is outside this chunk just before line 2483.
- Earlier chunks define the include guard, licensing header, many preceding NBIO/RCC/BIF register blocks, PCIe index/data registers, BIOS scratch registers, and other offsets used by the same consumers.
- Field-level meanings for every visible register require `nbio_6_1_sh_mask.h`; offsets alone do not describe bit layouts.
- The generated register database or script that explains reserved gaps, block ordering, aliases, and base-index choices is not visible in this chunk.
- Runtime behavior is implemented outside this header in NBIO, PSP, SR-IOV, PowerPlay, and SOC15 access code; this chunk supplies only address constants to those paths.
