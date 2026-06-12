# Chunk Research: chunk_6813a8024a50_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 54044-56584

## Scope

This chunk is a middle slice of the generated NBIO 7.11.0 shift/mask header. It is data-only C preprocessor content: register comments followed by `#define` constants for bitfield shifts and masks. There are no functions, structs, enums, inline helpers, or executable statements.

The chunk begins mid-register with mask-only definitions for `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS`; the matching shift definitions are before line 54044. It then covers the tail of `RCC_EP_DEV0_1` endpoint PCIe fields, BIF/BX instance 0 and instance 1 SYSDEC/BIFDEC/PF/VF register fields, RCC downstream and endpoint device 2 fields, RCC strap and EPF0 fields, GDC0 doorbell fields, and the start of GDC1 doorbell fields. It ends mid-register in `GDC1_S2A_MISC_CNTL`; the remaining masks for that register continue after line 56584.

## APIs And Data Defined

- The public API surface is the generated macro namespace for NBIO register fields. Consumers combine these `__SHIFT` and `_MASK` constants with matching register offsets from `nbio_7_11_0_offset.h`.
- The range contains 2,109 `#define` lines: 1,058 `__SHIFT` definitions and 1,055 `_MASK` definitions, plus several register comments with no visible field macros inside this slice.
- Common full-register fields use shift `0x0` and mask `0xFFFFFFFFL`, for example PCIE index/data registers, scratch registers, mailbox data words, CAM completion values, and config memory size.
- PCIe endpoint and downstream-port fields cover error reporting, interrupt enables/status bits, LTR messaging, DPA capability/control/substate power allocation, PME service timing, requester ID, RX ignore controls, TPH disable, and hidden-register decode controls.
- `BIF_BX0_*` and `BIF_BX1_*` SYSDEC groups define PCIE indirect index/data pairs, SBIOS and BIOS scratch registers, RLC/VCE/UVD interrupt control bits, and GFX MMIO register CAM address/remap/control/completion fields.
- `BIF_BX_PF0_*` and `BIF_BX_PF1_*` PF/VF groups define MM and RSMU indirect access fields, BME status, doorbell self-ring GPA aperture base/control fields, HDP coherency flush/invalidate controls, GPU HDP flush request/done bitmaps, PF transaction pending bits, address-LUT bypass, mailbox message buffers, mailbox interrupt/control, and VMHV mailbox fields.
- `BIF_BX0_*` and `BIF_BX1_*` BIFDEC1 groups define BIF control state: MM indirect access disable, bus/HDP/VGA coherency controls, scratch/reset/interrupt controls, clock request and pad controls, feature controls, doorbell interrupt/control, FB enable, BACO timers, memory type, NBIF GFX address LUTs, GFX reset, remap flush controls, BIF ring-buffer pointers/base/writeback address, mailbox index, GPUIOV config size, and PERST/PX/REFCLK/CLKREQ/PWRBRK pad controls.
- RCC strap groups define device ID, revision IDs, function enable, legacy device type, and D1/D2 support bits for `RCC_STRAP1_RCC_DEV0_EPF0_STRAP0` and `RCC_STRAP2_RCC_DEV0_EPF0_STRAP0`.
- GDC0 and GDC1 groups define A2S FIFO arbitration fields, NBIF GFX doorbell status, per-engine doorbell ranges for SDMA0-5, IH, VCN0/1, RLC, CSDMA, and VPE, ATDMA arbitration/weight fields, doorbell fence enables, and S2A miscellaneous doorbell 64-bit support and arbitration controls. VCN0/1 ranges include a `NEED_DEDUCT` bit; CSDMA uses a wider size mask (`0x00FF0000L`) than most other GDC doorbell ranges.

## Control Flow

There is no runtime control flow in this chunk. The effective consuming flow is compile-time and register-access driven:

1. NBIO-related code includes `nbio_7_11_0_offset.h` and this `nbio_7_11_0_sh_mask.h`.
2. Register helper macros paste symbolic register and field names into `regFIELD`, `FIELD__SHIFT`, and `FIELD_MASK` style constants.
3. Code reads, writes, or updates the MMIO register selected by the offset header, using the shift/mask constants in this chunk to isolate or place bitfields.
4. Hardware state then changes in NBIO, BIF/BX, RCC, PF/VF, HDP, mailbox, doorbell, and GDC blocks.

The chunk can therefore affect driver behavior only through generated constants. Incorrect values would not create a C branch, but they would make later MMIO updates touch the wrong bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- State represented by these fields includes PCIe endpoint/downstream error handling, interrupt routing/status, LTR/DPA power-management policy, hidden register decode enables, PME timing, requester ID fields, RX error-ignore policy, and TPH enablement.
- BIF/BX state includes PCIe indirect access, firmware scratch storage, interrupt controls, GFX MMIO CAM remapping, reset controls, clock/pad settings, BACO exit timing, memory type selection, address LUT configuration, and BIF ring-buffer producer/consumer pointers.
- PF/VF state includes doorbell aperture programming, HDP cache flush/invalidate requests and completions, transaction-pending status, PF mailbox transport/receive buffers, interrupt status/acknowledge bits, and VMHV mailbox flags.
- GDC state includes doorbell routing ranges, doorbell fence enablement per engine, 64-bit doorbell support-disable bits, and arbitration weights/modes for A2S, ATDMA, and S2A paths.
- Many repeated fields are instance-specific. `BIF_BX0_*` and `BIF_BX1_*`, `BIF_BX_PF0_*` and `BIF_BX_PF1_*`, and `GDC0_*` and `GDC1_*` generally share field shapes but refer to different hardware instances.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` includes this header with `nbio_7_11_0_offset.h` and is the most direct NBIO 7.11 consumer in the visible tree.
- Display resource files for DCN 3.5/3.5.1 include the matching offset header, so shared NBIO register names may be part of display-facing resource tables even when the shift/mask header is consumed through lower-level NBIO code.
- Register address selection depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`; this chunk only supplies bit positions and masks.
- Register read/write/update semantics depend on AMDGPU MMIO helpers and macro layers outside this header. The generated constants are not self-sufficient without those helpers and the NBIO base-address tables.
- The macro naming convention is part of the API: token-pasting consumers depend on exact register prefixes, field names, `__SHIFT`, and `_MASK` suffixes.

## Risks And Invariants

- Generated register-map fidelity is the main invariant. Changing a single mask or shift can silently program the wrong hardware bit while still compiling cleanly.
- Shift/mask pairs must remain consistent. For most fields the mask equals the field width shifted by `__SHIFT`; examples include one-bit controls, 8-bit scratch/range/priority fields, and wider packed revision or size fields.
- The requested chunk has intentional boundary mismatches: it starts with mask-only `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS` fields whose shifts are in the previous chunk, and it ends before the remaining `GDC1_S2A_MISC_CNTL` masks. Pair-check scripts must account for adjacent chunks.
- Some register comments have no visible field macros in this range, such as `RCC_EP_DEV0_1_EP_PCIE_LC_SPEED_CNTL`, `BIF_BX_PF0_BIF_ATOMIC_ERR_LOG`, and `BIF_BX_PF1_BIF_ATOMIC_ERR_LOG`. That may be intentional generated output rather than a missing implementation.
- Repeated instance groups are similar but not always interchangeable. For example PF0/PF1 and BIF_BX0/BIF_BX1 groups mirror each other, while RCC endpoint device numbering around DPA substate allocation uses mixed `DEV0_1` and `DEV0_2` prefixes that must not be normalized by hand.
- Doorbell range fields are regular but not identical: VCN ranges add `NEED_DEDUCT`, and CSDMA size uses a wider mask than the other GDC doorbell ranges. A mechanical refactor assuming all ranges have the same width would be wrong.
- Full-width `0xFFFFFFFFL` masks are intentional for data/index/scratch/mailbox registers. Static analysis should not treat them as suspicious just because they cover all bits.
- Numeric constants use an `L` suffix and generated uppercase hexadecimal style. Consumers may not care about formatting, but preserving it minimizes churn in generated headers.

## Unresolved Cross-Chunk References

- The previous chunk contains the missing `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS__*_SHIFT` definitions that correspond to the first four mask lines in this range.
- The next chunk contains the remaining `GDC1_S2A_MISC_CNTL` masks for fields whose shifts are visible at lines 56566-56580.
- The rest of `nbio_7_11_0_sh_mask.h` contains later NBIO field definitions and the closing include guard; this range is not a standalone header.
- Field semantics beyond names and bit positions require the ASIC register specification or the generated source database; this chunk does not explain hardware side effects such as write-one-to-clear, sticky status, or reset values.
- Absolute MMIO addresses require `nbio_7_11_0_offset.h` and the NBIO base-address data used by AMDGPU register helpers.
- The code paths that program these fields, including initialization, reset, doorbell setup, HDP flush, mailbox, BACO, and PCIe error/power-management flows, are outside this chunk.
