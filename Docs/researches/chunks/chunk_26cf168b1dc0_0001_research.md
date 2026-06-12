# Chunk Research: chunk_26cf168b1dc0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 1-2541

## Scope

This chunk is the opening slice of the generated AMD NBIO 2.3 register shift/mask header. It starts with the AMD MIT-style license and opens the `_nbio_2_3_SH_MASK_HEADER` include guard, then defines bitfield `__SHIFT` and `_MASK` macros for early NBIO, BIF, RCC, GDC, MSI-X, and PCIe SWUS configuration registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. It defines 2,138 `#define` lines across 14 visible `addressBlock` sections. The requested range ends in the middle of the `PSWUSCFG0_0_IRQ_BRIDGE_CNTL` field list: shifts and the first five masks are visible through `VGA_DEC_MASK`, while the remaining masks start on line 2542 and are outside this chunk.

## APIs And Data Defined

- The public API surface is a generated set of macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros give the field's low bit position, usually as a hex literal such as `0x0`, `0x8`, or `0x1f`.
- `_MASK` macros give the field mask after shifting, commonly as `0x...L`; narrow PCI configuration fields sometimes use 8-bit or 16-bit masks such as `0xFFL` or `0xFFFFL`.
- The file does not define register offsets. Consumers pair this header with the matching NBIO offset header and MMIO/SMN/PCI config access helpers.

Major visible register groups are:

- Indexed access and scratch spaces: `BIF_BX_PF_MM_INDEX`, `BIF_BX_PF_MM_DATA`, `BIF_BX_PF_MM_INDEX_HI`, `SYSHUB_INDEX*_OVLP`, `PCIE_INDEX*`, `PCIE_DATA*`, `SBIOS_SCRATCH_*`, and `BIOS_SCRATCH_*`.
- Interrupt-control and remap bits for RLC, VCE, UVD, GFX MMIO CAM windows, and SYSHUB indexed/data access.
- RCC strap registers: `RCC_BIF_STRAP0` through `RCC_BIF_STRAP6`, `RCC_DEV0_PORT_STRAP0` through `RCC_DEV0_PORT_STRAP9`, and endpoint-function straps for `RCC_DEV0_EPF0_*` and `RCC_DEV0_EPF1_*`.
- Endpoint and downstream PCIe controls: `EP_PCIE_*`, `DN_PCIE_*`, common `PCIE_*` controls, DPA capability/substate allocation fields, LTR controls, error controls, RX/TX controls, and link-speed strap enables.
- RCC device-level controls: error interrupt control, BACO/reset/VDM/margining, GPUIOV region, peer ranges, bus and config controls, XDMA aperture bounds, bus-number lists, requester ID restore, link power controls, and arbitration controls.
- BIF block controls: `BUS_CNTL`, reset, interrupt, CLKREQ pad control, doorbell control and interrupt status/clear/disable bits, framebuffer read/write enables, transaction-pending fields, BACO controls/timers, address LUTs, remapped HDP flush controls, ring-buffer pointers, mailbox index, MP1 interrupt, GPUIOV config sizes, and pad controls.
- PF-only BIF fields: BME status, atomic error logging, doorbell GPA aperture base/control, HDP flush request/done bits for CP0-CP9 and SDMA0/1, transaction pending, LUT bypass, transmit/receive mailbox buffers, mailbox control/interrupt bits, and VMHV mailbox fields.
- GDC and doorbell-routing fields: A2S/S2A mapping, response/reorder/tag allocation, NGDC clock gating and power gating, reserved registers, per-client doorbell ranges for SDMA/IH/MMSCH/ACV, and doorbell fence controls.
- GFX MSI-X table/PBA fields for four visible vectors: message address low/high, message data, mask bit, and four pending bits.
- The start of the PCIe SWUS config-decode block `PSWUSCFG0_0_*`, covering vendor/device ID, command/status, class/revision, cache/latency/header/BIST, bridge bus-number and aperture registers, interrupt line/pin, and a partial bridge-control field list.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by driver code and generated register-access macros.

The typical consuming flow is:

1. A source file includes `nbio_2_3_sh_mask.h` with `nbio_2_3_offset.h`.
2. Register helper macros select a register offset and use `__SHIFT`/`_MASK` constants to compose, extract, or update bitfields.
3. MMIO, indirect MMIO, SMN, or PCI configuration accessors read or write the resulting register value.
4. Hardware state changes in NBIO/BIF/RCC/GDC/PCIe blocks according to the selected field.

Visible in-tree consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, and SMU/power-management code such as `navi10_ppt.c`, `sienna_cichlid_ppt.c`, and BACO helpers. For example, power-management code tests `RCC_BIF_STRAP0__STRAP_PX_CAPABLE_MASK` to decide PX/BACO behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe mutable hardware state for NBIO 2.3: PCIe capabilities, link speed straps, interrupt enables/status bits, error reporting, reset behavior, doorbell routing, address translation/LUTs, BACO power state, ring buffer pointers, mailbox handshakes, MSI-X message state, and GDC arbitration/power-gating controls.
- Many fields are read-only strap or status fields from the driver's perspective, while others are writable control, clear, enable, mask, or disable bits. The header does not encode access policy; consumers must know whether a field is strap-derived, write-one-to-clear, sticky status, or normal read/write control.
- Multi-bit fields require both mask and shift to preserve neighboring fields. Examples include PCIe payload/link/latency encodings, aperture sizes, DPA power allocation, A2S response mapping, tag allocation, BACO timers, and bus/device/function identifiers.
- Several paired status/clear patterns are visible, such as mailbox valid/ack handshakes, BIF doorbell interrupt status/clear/disable groups, BME status with clear bit, atomic error log fields with clear bits, and HDP flush request/done bitmaps.

## Dependencies

- The matching offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk only defines field positions and masks.
- Accessor code depends on AMDGPU MMIO, indirect MMIO, SMN, and PCI config helpers outside this header. The indexed registers `BIF_BX_PF_MM_INDEX`, `SYSHUB_INDEX`, and `PCIE_INDEX` imply indirect-address/data programming sequences defined elsewhere.
- Power-management and BACO paths depend on strap fields such as `RCC_BIF_STRAP0__STRAP_PX_CAPABLE_MASK`, link-speed fields, BACO control fields, and reset/power-status fields.
- SR-IOV and virtualization paths depend on endpoint-function strap fields, GPUIOV config-size fields, PF/VF BIF mailbox fields, VMHV mailbox fields, and BME/transaction-pending status.
- Doorbell, HDP flush, and ring-buffer paths depend on BIF/GDC doorbell range, fence, interrupt, and writeback pointer fields.
- PCIe error handling depends on AER/error-control/status masks across endpoint, downstream, RCC, and SWUS config blocks.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any wrong shift or mask silently corrupts field extraction or read-modify-write operations and can program unrelated hardware bits.
- Mask and shift pairs must stay consistent. Multi-bit masks should align with their shift and width; a mismatch could pass compilation but write an invalid field.
- Macro names are part of the API. AMDGPU register helpers often token-paste register and field names, so renaming or changing suffixes can break compilation even if values are unchanged.
- Many fields are active-low or disabling controls, such as `*_DIS`, `*_IGNORE_*`, and error-report disable bits. A consumer that treats all enables/disables uniformly can invert behavior.
- Status/clear fields sharing a register require careful read-modify-write handling. Writing a full register value assembled from masks can accidentally clear sticky error or interrupt status bits.
- The visible header is generated and architecture-specific. Similar names in NBIF or later NBIO headers may have different bit positions, so values should not be generalized across ASIC generations.
- The include guard is opened here but closes much later in the 120,339-line file. This chunk is not a standalone compilable header.
- The chunk boundary splits `PSWUSCFG0_0_IRQ_BRIDGE_CNTL`, so any local completeness check will report missing masks for fields whose `__SHIFT` macros are visible in this chunk.

## Unresolved Cross-Chunk References

- Lines after 2541 contain the rest of `PSWUSCFG0_0_IRQ_BRIDGE_CNTL`, subsequent `PSWUSCFG0_0_*` PCIe SWUS configuration fields, many later replicated PF/VF/device blocks, and the closing `#endif`.
- Absolute register addresses and base-index information are outside this chunk and require the matching `nbio_2_3_offset.h` plus the access path used by each consumer.
- Field access semantics, reset defaults, and write-one-to-clear behavior are not encoded in this header; they must be confirmed from hardware documentation or consuming driver code.
- The reason for generated gaps, reserved fields, and duplicated layouts across endpoint functions is external to this chunk.
- The exact call paths that program each field are outside the requested range, including NBIO setup, BACO/power-management, SR-IOV mailbox handling, PCIe error handling, doorbell setup, and HDP flush logic.
