# Chunk Research: chunk_f8133e0c9431_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 56585-57899

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header segment. It contains only C preprocessor constants and address-block/register comments. There are no functions, types, variables, branches, loops, or executable statements in this range.

The range starts in the middle of `GDC1_S2A_MISC_CNTL`, covers BIF/RCC/PCIe/GDC bitfield definitions for the `BIF_BX2`, `RCC_*_DEV0_3`, `BIF_BX_PF2`, `RCC_DEV0_EPF0_1`, and `GDC2` families, and ends after the complete visible `GDC2_BIF_DOORBELL_FENCE_CNTL` masks. The next line outside the range is only the file-closing `#endif`.

## APIs And Data Defined

The exported API is a generated macro namespace for register field packing:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.

This slice defines 1,083 `#define` constants under 199 visible register comments. The visible address blocks are:

- `nbio_nbif0_bif_bx_SYSDEC`: `BIF_BX2_*` PCIe indexed access/data registers, SBIOS/BIOS scratch dwords, RLC/VCE/UVD interrupt-control fields, and GFX MMIOREG CAM address/remap/completion fields.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`: downstream PCIe reserved/scratch/control/config/RX/bus fields, hidden-register decode enables, error-reporting control, RX ignore flags, link-control notification disables, and LTR message info.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`: endpoint PCIe scratch/control, interrupt enable/status, RX/bus/config controls, LTR transmit controls, DPA capability/status/control and substate power allocation fields, PME, TX requester/override controls, error controls, RX controls, and link-speed placeholders.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF2 MM indexed register access fields (`MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`).
- `nbio_nbif0_bif_bx_BIFDEC1`: BIF indirect access, bus control, reset, interrupt, CLKREQ pad, feature, doorbell, framebuffer, transaction-pending, BACO, memory-type, address-LUT, reset-status, HDP flush remap, ring-buffer, mailbox-index, GPUIOV size, and pad-control field definitions.
- `nbio_nbif0_rcc_strap_BIFDEC1`: device/function strap fields for device id, revision ids, function enable, legacy type enable, and D-state support.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`: PF2 BME status, self-ring GPA doorbell aperture, HDP coherency flush controls, GPU HDP flush/invalidate request and done bitmaps, transaction-pending bits, LUT bypass, mailbox buffers/control/interrupts, and VMHV mailbox fields.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: EPF0 doorbell aperture enable and config memsize fields.
- `nbio_nbif0_gdc_GDCDEC`: GDC2 A2S FIFO arbitration, GFX doorbell status, doorbell ranges for SDMA/IH/VCN/RLC/CSDMA/VPE engines, ATDMA arbitration/weights, and doorbell fence enable fields.

Common layouts recur across the chunk: full 32-bit dword fields use `0xFFFFFFFFL`, one-bit controls/status use bit masks at their shift positions, address fields often start at bit 2 to preserve alignment, and repeated engine bitmaps map `CP0` through `CP9`, `SDMA0/1`, and `RSVD_ENG0` through `RSVD_ENG19` onto all 32 bits.

## Control Flow

There is no software control flow in this chunk. The only ordering is the generated register database order: address-block comments, register comments, shift macros, then mask macros.

The implied runtime use is external to this file:

1. Driver code selects a concrete NBIO 7.11.0 register offset from the companion offset/address header.
2. AMDGPU register helper macros combine the offset with these shift and mask constants to read, compose, or update individual fields.
3. Hardware programming code uses these constants while configuring PCIe/BIF decode, interrupts, doorbells, BACO, ring-buffer state, HDP flush/invalidate requests, mailbox handshakes, address LUTs, pad controls, and GDC2 doorbell routing/fencing.

Several register families imply ordered hardware protocols, but those protocols are not implemented here: indexed MMIO access pairs require index/data sequencing; interrupt status/clear/disable fields require status handling by caller code; BACO and reset fields require power/reset sequencing; HDP flush request/done bitmaps require request then poll/observe done; mailbox fields require valid/ack handshakes.

## State And Side Effects

The macros themselves create no runtime state and have no side effects beyond defining preprocessor symbols.

When consumed by register access code, the constants describe mutable hardware state:

- PCIe/BIF state: config decode enables, link/error/RX controls, LTR/DPA/PME fields, interrupt enables/status bits, bus-master/error state, requester IDs, and link-control notification behavior.
- Scratch and indexed-access state: SBIOS/BIOS scratch dwords, PCIe index/data windows, PF2 MM index/data windows, and mailbox index fields.
- Address translation and aperture state: GFX MMIO CAM/remap entries, NBIF GFX address LUT enable/mode/entries/bypass, self-ring GPA doorbell aperture base/size/mode, framebuffer read/write enable, and config memsize.
- Doorbell state: BIF doorbell controls, monitor/interrupt status/clear/disable bits, per-engine GDC2 doorbell ranges, doorbell aperture enable, doorbell sent status, 64-bit doorbell support disable bits inherited from the previous GDC1 register, and doorbell fence enables.
- Power/reset/low-power state: BIF reset controls, BACO enable/power-off/auto-exit/timers/mode fields, CLKREQ/PERST/PX/REFPADKIN/PWRBRK pad controls, and GFX reset finish indication.
- HDP coherency and flush state: coherency flush address controls plus PF2 GPU HDP flush-only, invalidate-only, flush request, and flush-done engine bitmaps.
- Ring-buffer and mailbox state: BIF ring-buffer enable/size/writeback/read/write pointer fields, PF2 mailbox transmit/receive dwords, valid/ack bits, mailbox interrupt enables, and VMHV compact mailbox data/valid/ack bits.

The header does not encode access permissions, reset values, legal enum values, polling requirements, or write-one-to-clear semantics. Status-looking fields such as `*_STATUS`, `*_DONE`, `*_PENDING`, `*_CURRENT`, or `*_SENT` should be validated against hardware documentation or call-site conventions before treating them as writable controls.

## Dependencies

This `_sh_mask` header segment depends on the corresponding NBIO 7.11.0 register offset/address definitions, especially:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`

Runtime users depend on AMDGPU register access helpers and generated register tables that pair register addresses with these field names. Semantic interpretation depends on the NBIO 7.11.0 hardware register database and surrounding AMDGPU code that knows when fields are safe to write, poll, clear, or preserve.

Neighboring chunks are needed because the requested range begins inside a register definition and this file is generated as one large contiguous macro namespace.

## Risks And Invariants

- The chunk begins at mask definitions for `GDC1_S2A_MISC_CNTL`; its shift definitions and register comment are in the previous chunk. A comment-only inventory would miss that partial register.
- Some register comments have no visible macros in this range, such as `RCC_DWNP_DEV0_3_PCIE_LC_SPEED_CNTL` and `BIF_BX_PF2_BIF_ATOMIC_ERR_LOG`. They are generated placeholders or registers with no exposed fields in this header segment, not executable omissions.
- Repetition is intentional across BIOS scratch registers, DPA substate allocation registers, NBIF address LUT entries, HDP engine bitmaps, mailbox dwords, and GDC2 doorbell ranges. Instance numbers and engine names must not be collapsed without checking hardware identity.
- Shift/mask pairing is precision-sensitive. Mixing a `BIF_BX2` field with `BIF_BX_PF2`, `RCC_DWN`, `RCC_DWNP`, `RCC_EP`, or `GDC2` names can compile but target unrelated bits.
- Reserved engine fields in HDP bitmaps consume real bits. Consumers should preserve or set them only according to the hardware protocol for the affected flush/invalidate operation.
- Full-register masks and high-bit masks are `L`-suffixed constants such as `0xFFFFFFFFL` and `0x80000000L`; callers should treat them as unsigned register bit patterns and avoid signed arithmetic assumptions.
- Read/modify/write users must preserve reserved bits and unrelated fields. This header provides bit positions only, not safe write masks for whole registers.
- Reset, BACO, doorbell, interrupt-clear, HDP flush, and mailbox handshake fields can have hardware-visible side effects when written by external code; safe ordering is outside this chunk.

## Unresolved Cross-Chunk References

- The previous chunk is required for the complete `GDC1_S2A_MISC_CNTL` definition, including its register comment and all visible shift macros before the masks at lines 56585-56595.
- The companion `nbio_7_11_0_offset.h` file is required to map these field definitions to concrete register addresses.
- Driver source outside this header is required to identify active NBIO 7.11.0 call sites, helper macros, access width, polling loops, and which fields are status, clear-on-write, read-only, or latched controls.
- Hardware documentation or the original generated register database is required to verify reset values, legal field encodings, reserved-bit handling, and safe programming order for PCIe error handling, BACO, doorbells, HDP flush/invalidate, mailbox handshakes, and GDC2 doorbell fencing.
