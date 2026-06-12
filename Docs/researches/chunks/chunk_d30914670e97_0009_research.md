# Chunk Research: chunk_d30914670e97_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 19466-22077

## Scope

This chunk is a generated-style AMD NBIO 7.4 register field header segment. It contains only C preprocessor constants for register bit shifts and masks; there are no functions, structs, enums, storage definitions, inline helpers, or executable branches in this line range.

The chunk begins mid-register with the tail of `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_CAP` and ends mid-register at `GDCSOC_RAS_LEAF5_STATUS__GDCSOC_RAS_LEAF5_STATUS_ERR_EVENT_GENN_STAT__SHIFT`, so both boundaries depend on adjacent chunks for complete register coverage.

## APIs and Exports

The exported API surface is the macro namespace consumed by AMDGPU/NBIO code when building or decoding register values:

- `*_SHIFT` macros define field bit positions.
- `*_MASK` macros define pre-shifted masks with `L` integer suffixes.
- Register groups are annotated by comment-only `addressBlock` markers such as `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_rcc_dev0_BIFDEC1`, `nbio_nbif0_gdc_GDCDEC`, `nbio_nbif0_nbif_sion_SIONDEC`, `nbio_nbif0_gdc_rst_GDCRST_DEC`, and `nbio_nbif0_gdc_ras_gdc_ras_regblk`.

Major macro families in this chunk:

- PCIe VF15 extended capability fields for ATS and ARI: `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_*` and `..._ARI_*`.
- Indirect access and scratch registers: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, `SYSHUB_INDEX_OVLP`, `PCIE_INDEX`, `PCIE_DATA`, `SBIOS_SCRATCH_*`, and `BIOS_SCRATCH_*`.
- BIF/RCC interrupt and PCIe endpoint controls: `BIF_RLC_INTR_CNTL`, `BIF_VCE_INTR_CNTL`, `BIF_UVD_INTR_CNTL`, `EP_PCIE_*`, `DN_PCIE_*`, and `PCIE_*`.
- RCC configuration, bus, SR-IOV, requester ID, aperture, margining, peer, XDMA, BACO, and bus-number fields: `RCC_*`.
- BIF bridge state, doorbell, HDP flush, framebuffer enable, ring buffer, mailbox, pad, and GPU IOV size fields: `BIF_*`, `GPU_HDP_FLUSH_*`, `MAILBOX_*`, `BIF_VMHV_MAILBOX`.
- GDC and SYSHUB clock/power/QoS/NIC400 fields: `NGDC_*`, `GDC0_*`, `SYSHUB_*`, `HST_CLK*`, `DMA_CLK*`, `NIC400_*`.
- SION traffic-shaping and credit registers for CL0-CL3 plus SION clock/livelock controls: `SION_CL*` and `SION_CNTL_REG*`.
- SHUB reset controls for PF/VF FLR, link reset, hard/soft resets, SDP port reset, and reset trailer controls: `SHUB_*_RST*`, `SHUB_*_RST_CTRL`.
- GDC RAS central/leaf control and status fields: `GDCL_RAS_CENTRAL_STATUS`, `GDCSOC_RAS_CENTRAL_STATUS`, `GDCSOC_RAS_LEAF*_CTRL`, `GDCSOC_RAS_LEAF2_MISC_CTRL`, and beginning of `GDCSOC_RAS_LEAF*_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time consumers include this header and use the masks/shifts to construct values for MMIO, indirect MMIO, PCI config, reset, RAS, interrupt, doorbell, mailbox, and power-management register accesses.

The implicit data flow is:

1. A driver call site chooses a register address from the matching offset header or register table outside this chunk.
2. It uses a `*_MASK` and `*_SHIFT` pair from this file to isolate, set, clear, or test a field.
3. The result is passed to register access helpers elsewhere in the AMDGPU/NBIO stack.

Because the constants are preprocessor macros, there is no type checking, range checking, or sequencing logic here. Correctness relies on consumers using the right register instance and matching mask/shift pair.

## State Modeled by This Chunk

The macros describe hardware state fields, not software-owned state. Visible state domains include:

- PCIe capability and protocol state: ATS enable/STU, ARI capability/control, DPA power allocation, LTR controls, PME timer, requester IDs, payload/read request size controls, TPH controls, AER/error reporting, malformed atomic operation handling, PASID/TPH/prefix receive ignores, link speed straps, and PCIe config decode controls.
- Register aperture and decode state: MM/SYSHUB/PCIE indirect index-data windows, BIOS/SBIOS scratch dwords, RCC config aperture sizes, F0 base, peer register ranges, XDMA bounds, graphics address LUT entries, and LUT bypass.
- Interrupt and error state: RLC/VCE/UVD command/hang/VM-busy interrupt enables, RCC invalid access and doorbell read error logs, BIF doorbell interrupt masks, RAS interrupt vector select, mailbox interrupt enables, RAS central/leaf detection/control/status bits.
- Doorbell and mailbox state: self-ring GPA aperture base/control, SDMA/IH/MMSCH/ACV doorbell ranges, doorbell fence enables, HDP flush request/done bits for CP0-CP9 and SDMA0-1, transmit/receive message buffers and valid/ack bits.
- Power/reset/clock state: BACO enable/power-off/auto-exit/timers, PX/CLKREQ/PERST/WAKE pad controls, MGCG controls for GDC/SYSHUB, SION clock-gating overrides, SHUB PF/VF FLR reset bits, link reset bits, hard/soft reset enables, and SDP port resets.
- QoS/traffic shaping state: SYSHUB dynamic scaling and transaction idle counters, NIC400 outstanding/rate/flow-control/QoS ranges, SION burst target, time slot, and credit allocation masks for four client groups.

## Dependencies

This header fragment depends on external context for meaning and safe use:

- Register offsets are not defined in this chunk; callers need the paired NBIO 7.4 offset header or generated register address definitions.
- Field access helpers are external, commonly AMDGPU register macros/functions that combine `*_SHIFT` and `*_MASK` with MMIO reads/writes.
- Hardware semantics come from AMD NBIO/GDC/SYSHUB/RCC specifications. This chunk exposes bit layout only; it does not encode reset values, access permissions, side effects, or required programming order.
- Several fields imply dependencies on PCIe, SR-IOV, ATS/ARI, RAS, BACO, GFX/HDP, SDMA, IH, MMSCH, VCE/UVD, MP1/RSMU, and NIC400/SION subsystems.

## Risks and Sharp Edges

- Boundary incompleteness: the chunk starts after the first `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_CAP__INVALIDATE_Q_DEPTH__SHIFT` line and ends before the full `GDCSOC_RAS_LEAF5_STATUS` mask set. Any merged report must stitch these with adjacent chunks.
- Repeated register patterns invite copy/paste or script-generation drift. Examples include `GDC0_*` mirroring non-prefixed GDC fields, `SION_CL0` through `SION_CL3`, `NIC400_3_ASIB_0` and `_1`, and RAS leaf controls/statuses.
- Some comments have no following field definitions in this chunk, notably `BIF_ATOMIC_ERR_LOG`; this may mean the register has no documented fields in this generated mask header or that definitions exist outside this window.
- Many fields are write-sensitive hardware controls. Incorrect use can mask errors, disable reporting, trigger resets, alter doorbell routing, affect coherency flushes, or change power/reset behavior.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` use a signed `long` suffix on some architectures. Linux builds tolerate these generated constants, but external tooling should avoid assuming signedness.
- Mask/shift pairs are untyped and not linked by the compiler. A consumer can accidentally combine a field mask from one register with a shift from another register.
- Some fields represent status/clear semantics, for example flush done bits, BME status clear, interrupt status, reset request bits, and RAS status. This file does not say whether bits are read-only, write-one-to-clear, sticky, pulse, or level-sensitive.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_CAP`, including at least the `INVALIDATE_Q_DEPTH` shift before line 19466 and likely preceding VF15 PCIe capability blocks.
- Next chunk: completes `GDCSOC_RAS_LEAF5_STATUS`, continues `GDCSOC_RAS_LEAF6_STATUS`, and may include additional GDC RAS or following BIF configuration blocks.
- Register address definitions and include guards are outside this chunk, so this report cannot determine the actual MMIO/PCI config addresses, header guard name, generated provenance, or include relationships.
- Runtime consumers are outside this header window. The report infers use by AMDGPU/NBIO register access code, but no call sites are visible here.
