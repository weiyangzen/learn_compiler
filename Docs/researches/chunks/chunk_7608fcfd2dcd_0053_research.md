# Chunk Research: chunk_7608fcfd2dcd_0053

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 128936-131465

## Scope

This chunk is part of the generated AMD NBIO 6.1 ASIC register shift/mask header. It exports preprocessor constants for several register families: the tail of a DWC E12MP PHY X4_3 common-memory block, lane PCS/FSM/AON/IRQ/PMA/TX/RX control registers for the same PHY instance, KPFIFO3 and KPNP3 LCU/DXIO-facing registers, and NBIF PF/VF decode registers for virtual functions VF0 through the first part of VF4.

The chunk contains 2,023 `#define` entries: 1,014 `__SHIFT` constants and 1,009 `_MASK` constants. It starts at `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN6_B0_R15` and ends mid-register in `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX`; the remaining masks for that VF4 mailbox register are in the next chunk.

## APIs And Exports

The public surface is macro-only. There are no functions, structs, enums, executable statements, or static data definitions in this range. Consumers use the generated constants as field metadata:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a register field.
- `REGISTER__FIELD_MASK` gives the already-positioned mask for the same field.

Major exported groups:

- `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN6_B*_R*`: common PHY memory data registers, covering `B0_R15` through `B6_R31`; each visible register exposes a 16-bit `DATA` field with shift `0x0` and mask `0xFFFFL`.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_*`: common digital controls for PHY lane/shared PLL state, including `CMN_CTL`, MPLLA/MPLLB bandwidth override, spread-spectrum control override, and SSC enable override.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_PCS_XF_*`: PCS transmit and receive override/PCS interface definitions, including rate, width, pstate, low-power detect, MPLL select/enable, reset/request handshake, RX adaptation controls, VCO/ref load overrides, equalization fields, ACK/FOM/status fields, and lane number.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_FSM_*`: FSM override, status, memory-address monitor, fast-path calibration/adaptation flags, and common calibration status.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_AON_*`: always-on analog/adaptation state such as AFE/DFE offsets, phase adjustment, coarse tune, RTUNE values, adaptation result fields, slicer controls, common calibration status, adaptation controls, and fast flags.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_IRQ_CTL_*`: RX reset/request/rate/pstate/adaptation interrupt status, clear, reset-return request, and IRQ mask fields.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_PMA_XF_*`, `TX_CTL_*`, and `RX_CTL_*`: PMA override/status handshakes, MPLL state, RTUNE request/ack, TX/RX request/reset overrides, TX FSM/clock controls, RX FSM/LOS/data-enable override controls, and continuous adaptation/offcan status.
- `KPFIFO3_*`: `nbio_lcu_kpfifo_kpfifo3_kpfifo_dir` field definitions for hardware version, four primary TX FIFO lane control registers, and PCS/PMA soft reset. The lane controls repeat fields such as `LinkID`, FIFO read-pointer offset, depth, bypass, init mode, standalone mode, and hardware debug bits.
- `KPNP_SNPS3_*`: `nbio_lcu_kpnp_kpnp3_kpnp_dir` field definitions for KPNP hardware version, PHY info, lane IDs, per-lane TX/RX request and acknowledge state, PMA controls, PHY/lane soft reset, and register-reset behavior on DXIO PHY reset.
- `BIF_BX_DEV0_EPF0_VF[0-4]_*`: NBIF BIF PF/VF decode definitions for VF0, VF1, VF2, VF3, and the visible start of VF4. Each VF group includes MM index/data access, BME status, atomic error logging, doorbell aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for CP0-CP9 and SDMA0-SDMA1, transaction-pending flags, mailbox transmit/receive data buffers, mailbox control, interrupt control, and VMHV mailbox fields.

## Control Flow

There is no runtime control flow in this header chunk. The ordering is generated register-order layout:

1. It continues the `RAWCMNX_DIG_MEM_CMN6` data-register table from the previous chunk at bank `B0_R15`.
2. It completes visible common-memory banks through `B6_R31`.
3. It switches to DWC E12MP common digital and lane digital PCS/FSM/AON/IRQ/PMA/TX/RX control field definitions.
4. It begins new generated address-block sections for `nbio_lcu_kpfifo_kpfifo3_kpfifo_dir` and `nbio_lcu_kpnp_kpnp3_kpnp_dir`.
5. It then enters repeated NBIF address-block sections for `nbio_nbif_bif_bx_dev0_epf0_vfN_SYSPFVFDEC` and `..._BIFPFVFDEC1`, expanding the same PF/VF decode register pattern for VF0, VF1, VF2, VF3, and part of VF4.

Runtime behavior is supplied by code that reads, masks, shifts, and writes the hardware registers. This chunk only describes bit positions.

## State

The state represented here is hardware register state, not in-memory C state.

- PHY common state: CMN6 memory data fields, common control bits, MPLLA/MPLLB bandwidth override, SSC increment/count/saturation controls, and SSC enable override.
- PCS request/ack state: TX/RX reset, request, rate, width, pstate, low-power detect, MPLL selection/enables, detect-RX requests/results, PCS/override ACKs, and lane number.
- RX adaptation and equalization state: AFE/DFE adaptation enables, adaptation request/continuous/offcan controls, VCO and ref load override values, LOS threshold, equalizer ATT/VGA/CTLE/DFE fields, adaptation ACK/FOM, and TX pre/main/post direction fields returned by RX logic.
- FSM/calibration state: FSM jump/command override, FSM status flags, fast calibration/adaptation flags, common calibration init/done, AFE/DFE IDAC/VDAC offsets, RTUNE values, initial power-up done, RX adaptation result fields, slicer controls, and lane common-calibration status.
- Interrupt state: RX-side interrupt latches, clear bits, reset-return request, and per-source interrupt masks.
- KPFIFO/KPNP state: FIFO lane configuration, PHY/lane request/ack controls, PMA reference/lane disable controls, soft resets, PHY identity/version fields, and register-reset policy.
- NBIF VF state: per-VF indirect MM index/data apertures, bus-master-enable status, atomic error latches and clear bits, doorbell aperture setup, HDP flush requests and completion bits, transaction-pending indicators, mailbox data/control/interrupt state, and compact VMHV mailbox status/data bits.

Most DWC PHY registers in this range are 16-bit masks with `L` suffixes; KPFIFO, KPNP, and NBIF PF/VF decode registers use 32-bit masks. Many fields are single-bit controls or latches, while data/index/mailbox fields use full-width masks such as `0xFFFFFFFFL`.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Include guard, SPDX/license text, and any top-level generated-file context appear earlier in `nbio_6_1_sh_mask.h`.
- Register address/offset definitions are not in this chunk and are expected in paired NBIO/NBIF offset headers.
- Consumers pair these shift/mask macros with AMDGPU register access helpers or generated register tables when performing read-modify-write sequences.
- Address-block comments mark generated hardware namespaces but are not C declarations; tooling that consumes them must parse comments separately from macros.

Known direct in-tree includes of `nbio_6_1_sh_mask.h` under `sources/linux/drivers/gpu/drm/amd` include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`

Spot checks for representative macros from this chunk found definitions here but no non-header C references in the AMD GPU subtree. Related NBIF VF mailbox macro names also appear in other generated ASIC-version headers, indicating a repeated hardware register schema across NBIO/NBIF generations.

## Risks

- Boundary truncation risk: the chunk begins after earlier `RAWCMNX_DIG_MEM_CMN6_B0_R*` entries and ends before completing `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX`. Adjacent chunks are required before treating those register families as complete.
- Generated-header drift risk: any manual mismatch between a `__SHIFT` and `_MASK` pair can corrupt register programming without compiler diagnostics.
- Width risk: this range mixes 16-bit PHY masks and 32-bit NBIF/KPFIFO/KPNP masks, all with `L` suffixes. Consumers should use appropriately wide unsigned operations when composing values, especially for high-bit masks such as `0x80000000L`.
- Reserved-field risk: many registers expose `RESERVED_*` masks. Runtime code should preserve reserved bits unless a generated sequence or hardware specification requires otherwise.
- Hardware side-effect risk: reset, soft-reset, override enable, PLL, PMA, adaptation, interrupt-clear, HDP flush, and mailbox-valid/ack fields can affect live device state if written incorrectly.
- Repetition risk: the VF0-VF4 register groups are nearly identical except for the VF index. Mechanical use or refactoring can accidentally mix fields across VFs because the macro names differ only by `VF0`, `VF1`, `VF2`, `VF3`, or `VF4`.
- Clear-on-write ambiguity: fields named `CLEAR_*`, `*_IRQ_CLR`, and mailbox ACK/VALID bits imply side effects, but this macro-only chunk does not describe write semantics.

## Unresolved Cross-Chunk References

- Previous chunk: required for the earlier `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN6_B0_R0` through `B0_R14` entries and any address-block context that precedes line 128936.
- Next chunk: required for the remaining `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX` masks after `VMHV_MAILBOX_TRN_MSG_DATA_MASK`, and for the following VF5 PF/VF decode blocks visible immediately after this range.
- Companion generated headers: register offsets, base addresses, and instance tables are outside this shift/mask chunk.
- Runtime usage context: exact call paths for programming DWC E12MP PHY, KPFIFO/KPNP, and NBIF VF mailbox/HDP flush fields must be resolved from NBIO/DXIO/AMDGPU source files that include this header.
