# Chunk Research: chunk_4e421c771e89_0020

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 46502-48482

## Scope

This chunk is part of a generated AMD NBIO 7.4 register field mask header. It contains C preprocessor constants only; there are no functions, structs, inline helpers, branches, loops, or runtime side effects in this range.

The API surface is the generated macro convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: bit mask for that field.

These macros are hardware contract data for NBIO/BIF/RCC register programming. They are normally consumed with matching register address macros from the companion NBIO offset header and used by AMDGPU code through MMIO access helpers.

## Major Register Groups

### Tail of VF7 GFX MSI-X, lines 46502-46525

The chunk starts in the middle of the `nbio_nbif0_rcc_dev0_epf0_vf7_BIFDEC2` MSI-X block. Visible definitions finish the VF7 graphics MSI-X table:

- `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_MSG_DATA` exposes the full 32-bit message data field.
- `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_CONTROL` exposes the one-bit vector mask.
- `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT2_ADDR_LO`, `_ADDR_HI`, `_MSG_DATA`, and `_CONTROL` expose the low aligned message address, high message address, message payload, and mask bit for vector 2.
- `RCC_DEV0_EPF0_VF7_GFXMSIX_PBA` exposes pending bits 0-2.

The register comment and earlier fields for VF7 vector 1 are outside this chunk.

### VF8-VF15 repeated SR-IOV virtual-function blocks, lines 46528-48437

Most of the range is a repeated per-VF register pattern for `VF8` through `VF15`. Each VF has the same generated groups under three address-block comments:

- `nbio_nbif0_bif_bx_dev0_epf0_vfN_SYSPFVFDEC`
- `nbio_nbif0_rcc_dev0_epf0_vfN_BIFPFVFDEC1`
- `nbio_nbif0_bif_bx_dev0_epf0_vfN_BIFPFVFDEC1`
- `nbio_nbif0_rcc_dev0_epf0_vfN_BIFDEC2`

For each VF, the `SYSPFVFDEC` group defines indirect MMIO access window fields:

- `MM_INDEX`: `MM_OFFSET` plus the high `MM_APER` aperture bit.
- `MM_DATA`: full 32-bit data payload.
- `MM_INDEX_HI`: full-width high MMIO offset component.

For each VF, the RCC `BIFPFVFDEC1` group defines virtual-function management and SR-IOV status fields:

- `RCC_ERR_LOG`: invalid SR-IOV register access and doorbell read access status bits.
- `RCC_DOORBELL_APER_EN`: one-bit doorbell aperture enable.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full 32-bit configuration values.
- `RCC_IOV_FUNC_IDENTIFIER`: low function identifier bit and high `IOV_ENABLE` bit at bit 31.

For each VF, the BIF `BIFPFVFDEC1` group defines BIF status, doorbell, coherency, flush, mailbox, and VMHV fields:

- `BIF_BME_STATUS`: `DMA_ON_BME_LOW` status and its clear bit.
- `BIF_ATOMIC_ERR_LOG`: unsupported-request atomic error cause bits and matching clear bits for opcode, request-enable-low, length, and non-relaxed fields.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH/LOW`: full 32-bit GPA aperture base halves.
- `DOORBELL_SELFRING_GPA_APER_CNTL`: aperture enable, mode, and size fields.
- `HDP_REG_COHERENCY_FLUSH_CNTL` and `HDP_MEM_COHERENCY_FLUSH_CNTL`: one-bit flush address/control fields.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: matching CP0-CP9 and SDMA0-SDMA1 request/done bits.
- `BIF_TRANS_PENDING`: master and slave transaction pending bits.
- `NBIF_GFX_ADDR_LUT_BYPASS`: one-bit LUT bypass control.
- `MAILBOX_MSGBUF_TRN_DW0` through `_DW3` and `MAILBOX_MSGBUF_RCV_DW0` through `_DW3`: full 32-bit transmit and receive mailbox data dwords.
- `MAILBOX_CONTROL`: transmit valid/ack and receive valid/ack handshake bits.
- `MAILBOX_INT_CNTL`: valid and ack interrupt-enable bits.
- `BIF_VMHV_MAILBOX`: compact VM-to-hypervisor mailbox interrupt-enable, transmit/receive data, valid, and ack fields.

For each VF, the RCC `BIFDEC2` group defines graphics MSI-X table fields:

- `GFXMSIX_VECT0`, `GFXMSIX_VECT1`, and `GFXMSIX_VECT2` address-low, address-high, message-data, and vector-control mask fields.
- `GFXMSIX_PBA` pending bits 0-2.

This repeated structure accounts for nearly all visible macros in the chunk. The field shapes are consistent across VF8, VF9, VF10, VF11, VF12, VF13, VF14, and VF15.

### IOHC interrupt EOI and RAS global status, lines 48439-48480

After the VF15 MSI-X block, the chunk defines global NBIO status/interrupt macros:

- `IOHC_INTERRUPT_EOI`: end-of-interrupt bits for `SMI_EOI`, `SCI_EOI`, and `NMI_EOI`.
- `RAS_GLOBAL_STATUS_LO`: low global RAS status bits for parity corrected/non-fatal/fatal/SERR events, HPLGWA NMI/SCI/SMI, software SMI/SCI/NMI, APML NMI, APML sync flood, pinned sync flood NMI, and private APML sync flood.
- `RAS_GLOBAL_STATUS_HI`: high global RAS status bits for `PCIE0PortAErr` and `NBIF0PortAErr`.

The chunk ends at the file's `#endif`, so it includes the close of the outer include guard but not its opening.

## Control Flow and State

There is no local C control flow. The effective control flow is in external driver code that includes this header, combines masks and shifts with register addresses, and performs MMIO reads or writes.

The represented state is hardware state:

- Per-VF SR-IOV state: invalid register access status, IOV enable, function identifier, config memory size, and reserved config data.
- Doorbell state: doorbell aperture enable, selected-ring GPA aperture base, aperture mode, aperture size, and LUT bypass.
- BIF error/transaction state: BME low tracking, atomic unsupported-request logging/clearing, and master/slave transaction pending bits.
- Coherency/flush state: HDP register/memory flush controls plus request/done bits for CP0-CP9 and SDMA0-SDMA1.
- Mailbox state: transmit/receive dword buffers, valid/ack handshakes, interrupt enables, and VMHV mailbox compact data/handshake fields.
- MSI-X interrupt state: per-vector message address/data/mask bits and pending-bit-array state for graphics MSI-X vectors 0-2.
- Global interrupt/RAS state: IOHC EOI bits and low/high RAS global status indicators.

## Dependencies

- This header depends on the C preprocessor and the include guard opened earlier in `nbio_7_4_sh_mask.h`.
- It is intended to be paired with the matching NBIO 7.4 offset/address header; this chunk supplies shifts and masks but no register addresses.
- The address-block comments identify generated hardware decode regions for NBIO/NBIF0 BIF and RCC virtual-function blocks.
- Runtime consumers must use AMDGPU/NBIO register access helpers and the relevant hardware programming sequence; the macros alone do not encode access width, read/write permissions, reset values, write-one-to-clear semantics, or ordering requirements.
- The repeated VF8-VF15 symbols depend on surrounding chunks for the equivalent VF0-VF7 symbol set and on hardware documentation for semantic interpretation.

## Risks

- This file is generated hardware contract data. Manual changes can compile cleanly while corrupting register programming or interrupt handling.
- Many masks are full-width `0xFFFFFFFFL`, and some fields use bit 31 masks such as `0x80000000L`. Consumers should preserve existing unsigned 32-bit register idioms to avoid signedness or promotion mistakes.
- Some status and clear fields share adjacent registers and naming patterns, especially `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`. Call sites need hardware knowledge before writing clear bits.
- Doorbell aperture, LUT bypass, HDP flush, mailbox, and MSI-X fields are per-virtual-function. Using the wrong VF macro can route interrupts, doorbells, or mailbox state to the wrong SR-IOV function.
- The repeated generated blocks are highly similar. Search-and-replace edits or generated-code regeneration mismatches could accidentally skew one VF's field layout from the others.
- `IOHC_INTERRUPT_EOI` and `RAS_GLOBAL_STATUS_*` are global-looking symbols immediately after per-VF symbols. Consumers or tooling should not infer they belong to `VF15` merely because they follow the VF15 address block textually.

## Unresolved Cross-Chunk References

- The chunk begins mid-register at `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_MSG_DATA`; the comment for that register and earlier VF7 MSI-X vector 0/vector 1 fields are before line 46502.
- Full VF0-VF7 SR-IOV and MSI-X definitions are in earlier chunks and are needed to compare the complete per-VF generated pattern.
- The outer include guard, file provenance, and any generated-header metadata are before this chunk; only the closing `#endif` is visible at line 48482.
- Register address macros are outside this file in the matching NBIO 7.4 offset header.
- Runtime interpretation depends on AMDGPU call sites and hardware documentation outside this generated shift/mask header.
