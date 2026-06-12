# Chunk Research: chunk_9141e0256e74_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 17474-19914

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header for AMDGPU. It contains C preprocessor definitions for register bitfield shifts and masks, grouped by register-name comments and address-block comments. It does not define functions, structs, enums, inline helpers, or runtime logic.

The range starts inside the `BIF_BACO_EXIT_TIMER1` field list, after some of that register's shift definitions and first mask already appeared in the previous chunk. It then covers BACO exit timers, GFX address LUT fields, SR-IOV VF enable/status bitmaps, reset/ring-buffer/mailbox/pad/power-control fields, RCC device and strap fields, PF/VF BIF mailbox and HDP flush fields, GDC/SUM/SUC/shadow indexed access fields, PF1 MM index/data fields, and the beginning of the VF0 PCI configuration-space field map. The chunk ends inside `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL`; the remaining `LINK_CNTL` masks and following VF0 PCIe config registers are outside the requested range.

## APIs And Data Defined

- The public API surface is 2,164 `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants encode the low bit position of a field. `*_MASK` constants encode the already-shifted mask value, with a trailing `L` suffix on most 32-bit values.
- There are 253 visible register-comment groups and 8 visible address-block comments:
  - pre-address-block NBIF/BIF fields before line 18194, including BACO, LUT, VF, ring-buffer, pad, GPIO, CLDO, and S5 controls.
  - `nbio_nbif0_rcc_dev0_BIFDEC1` for RCC control, bus, aperture, host/peer, link, and requester-id fields.
  - `nbio_nbif0_rcc_strap_BIFDEC1` for RCC global strap, port strap, EPF0 strap, and EPF1 strap fields.
  - `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1` for PF BME/atomic error, doorbell selfring GPA aperture, HDP coherency/flush, transaction-pending, LUT bypass, mailbox, interrupt, and VMHV mailbox fields.
  - `nbio_nbif0_gdc_GDCDEC` for SHUB/GDC clock-gating, power-gating, arbitration, wakeup, and doorbell-status fields.
  - `nbio_nbif0_bif_swus_SUMDEC` and `nbio_nbif0_rcc_shadow_reg_shadowdec` for indexed data access and shadowed PCI bridge window fields.
  - `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1` for PF1 MM index/data fields.
  - `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` for VF0 PCI config-space fields.
- Repeated bitmap APIs include `VF_REGWR_EN`, `VF_DOORBELL_EN`, `VF_FB_EN`, and corresponding `*_STATUS` registers. These expose one bit per VF0 through VF30; `VF_DOORBELL_EN` also exposes `VF_DOORBELL_RD_LOG_DIS` at bit 31.
- The NBIF GFX address LUT APIs include `NBIF_GFX_ADDR_LUT_CNTL` fields for enable, MSI address mode, and broadcast mode, plus `NBIF_GFX_ADDR_LUT_0` through `_15` `ADDR` fields.
- RCC APIs expose control/state fields for SR-IOV invalid-access interrupts, BACO request disables, DB aperture reset enable, VDM support, PCIe margining capability parameters, GPUIOV region selection, host VM enable, console IOV mode/stride, peer register ranges, bus-control policy, VGA/config apertures, XDMA bounds, feature-control quirks, bus/device-function lists, link control, and LTR/MH arbitration.
- Strap APIs encode hardware configuration straps for BIF-wide behavior, port capabilities, EPF0, and EPF1. Visible fields cover PCIe generation support, PX/ROM/VGA/GPUIOV capabilities, BAR sizing, SR-IOV page/VF counts and VF mapping, AER/ACS/ATS/PASID/MSI/MSI-X/FLR/power-management features, class/vendor/device IDs, RTR timing, link width/speed, equalization presets, LTR/OBFF/atomic/TPH/DOE support, and power-budget data.
- PF/VF BIF APIs expose BME-low status/clear bits, unsupported atomic error logging and clearing, doorbell selfring GPA aperture base/control fields, HDP flush/invalidate selectors, GPU HDP flush request/done bitmaps for CP0-CP9, SDMA0-SDMA1, and reserved engines 0-19, transaction-pending bits, PF mailbox message buffers, mailbox control/interrupt bits, and VMHV mailbox handshaking.
- VF0 PCI config APIs mirror standard PCI/PCIe config fields: vendor/device ID, command/status, revision/class/cache/latency/header/BIST, BAR1-BAR6, CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, grant/latency, PCIe capability header, device capability/control/status, link capability, and the first part of link control.

## Control Flow

There is no executable control flow in this chunk. Its control-flow impact is indirect through consumers that include `nbio_4_3_0_sh_mask.h` with the matching offset header and use register helper macros.

Typical consuming flow:

1. A C source includes `nbio/nbio_4_3_0_offset.h` and this shift/mask header.
2. Code reads or writes an NBIO register through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `REG_GET_FIELD`, or `REG_SET_FIELD`.
3. The offset macro identifies the register address, while these `__SHIFT` and `*_MASK` macros isolate, test, update, or compose individual hardware fields.
4. Hardware state changes then drive later driver decisions, for example BACO/power-management sequencing, SR-IOV VF access policy, PCIe feature enablement, mailbox handshakes, HDP flush completion polling, and config-space capability exposure.

Because these are preprocessor constants, a wrong mask or shift does not create a local branch bug; it causes downstream reads/writes to inspect or modify the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- The constants describe mutable hardware state in NBIO/RCC/BIF/GDC/register-shadow blocks.
- SR-IOV state represented here includes per-VF register-write, doorbell, and framebuffer enable/status bitmaps, console IOV mode, VF offsets/strides, SR-IOV total VF and page-size straps, VF BAR aperture sizes, VF reset/FLR/D3 timing, and VF0 PCI config fields.
- PCIe and platform state represented here includes BACO exit timers, PCIe generation and lane/equalization strap settings, link power-management capabilities, margining support, payload/read-request sizing, ACS/AER/ATS/PASID/atomic capabilities, and device/link control/status bits.
- Memory and coherency state represented here includes GFX address LUT entries, LUT bypass, HDP flush/invalidate control, GPU HDP flush request/done state, BAR/base-address fields, peer framebuffer offsets, XDMA aperture bounds, and shadow bridge memory/IO windows.
- Mailbox and interrupt state represented here includes PF message-buffer transmit/receive DWORDs, mailbox control/interrupt bits, VMHV mailbox valid/ack bits, MP1 interrupt control, and invalid-register-access interrupt enable.
- Power, reset, and clock state represented here includes BACO controls, S5 memory controls, CLDO controls, GPIO/pad controls, NGDC clock gating, NGDC power gating, early wakeup, and reset-related straps.

## Dependencies

- The matching offset API is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; this chunk only defines fields, not register addresses.
- Direct in-tree consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, which includes this header and uses fields such as `BIF_BX_PF_GPU_HDP_FLUSH_DONE__CP*_MASK`/`SDMA*_MASK` for HDP flush handling and RCC strap masks for revision/capability reads.
- SMU 13 power-management files such as `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` include the NBIO 4.3.0 offset and sh/mask headers for NBIO strap/power-management queries.
- Display resource files for DCN 3.2 generation include the NBIO 4.3.0 offset header; field-level uses may be indirect through shared AMDGPU register macros and tables.
- Register access depends on AMDGPU SOC15 helpers and field helpers outside this header, especially `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- Hardware meaning depends on the generated NBIO 4.3.0 register database. This header is the generated contract; it does not document reset values, access type, side effects, or legal value ranges.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. Any changed shift or mask can silently corrupt hardware access while still compiling.
- Macro names are part of the API. Consumers rely on token-pasted and direct names matching the offset header and SOC15 register helpers.
- Shift and mask pairs must stay consistent. For a field at shift `n` with width `w`, the mask should cover exactly those shifted bits; manual edits risk mismatched pairs.
- The range starts mid-register. `BIF_BACO_EXIT_TIMER1` is incomplete locally, so chunk-local completeness checks must account for previous lines.
- The range ends mid-register. `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL` has only shift definitions through `HW_AUTONOMOUS_WIDTH_DISABLE` in this chunk; its later shifts/masks are in the next chunk.
- Repeated VF and HDP engine bitmaps are intentionally regular. Off-by-one errors in VF number, CP number, SDMA number, or reserved-engine number would compile but change isolation or coherency behavior.
- Several strap groups have sparse numbering or comment-only placeholders, for example some `RCC_DEV0_EPF1_STRAP*` comments appear without fields. A generator or validator must not assume every numbered strap has visible fields in this slice.
- Strap fields describe hardware capabilities and policy defaults. Treating them as ordinary writable runtime controls can be risky unless the corresponding register access semantics are known externally.
- PCI config-space fields use 8-bit, 16-bit, and 32-bit mask widths. Consumers must preserve the register width and write-one-to-clear or side-effect semantics defined outside this header.
- Some fields are clear bits, status bits, or request/done handshake bits. Reusing a mask without understanding its access semantics can clear latched errors or deadlock polling code.

## Unresolved Cross-Chunk References

- Lines before 17474 contain the beginning of `BIF_BACO_EXIT_TIMER1`, including its register comment and earlier shift/mask definitions.
- Lines after 19914 contain the rest of `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL`, including masks, plus subsequent VF0 PCIe config registers such as link status and later extended capabilities.
- Register offsets for every field in this report are outside this file slice and must be resolved through `nbio_4_3_0_offset.h`.
- Runtime access semantics, reset values, legal values, and side effects are not present in this header; they require the hardware register specification or generated metadata source.
- The actual driver flows that use these constants are outside this chunk, primarily NBIO initialization, BACO/power management, SR-IOV/GPUIOV setup, mailbox handling, HDP flush handling, and PCIe config/capability code.
- The header-level include guard and full file structure are outside this middle slice; this chunk is not a standalone compilable header.
