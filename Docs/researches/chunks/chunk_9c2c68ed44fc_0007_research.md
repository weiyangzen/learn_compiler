# Chunk Research: chunk_9c2c68ed44fc_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 14946-17473

## Scope

This chunk is a middle slice of the generated AMD NBIO 4.3.0 register shift/mask header. It starts inside the `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP2` mask block and ends inside the `BIF_BACO_EXIT_TIMER1` mask block, so it is not a standalone syntactic or semantic unit.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, branches, or executable statements. The visible definitions are `#define` constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by AMDGPU/NBIO code to pack and unpack PCIe/NBIO register fields.

The visible register coverage includes the tail of EPF2 PCIe device capability 2, the rest of the EPF2 function configuration capability blocks, a full EPF3 function configuration block, NBIO/BIF scratch and MMIO index/data registers, downstream and endpoint PCIe control blocks, strap controls, interrupt controls, doorbell controls, framebuffer access enables, transaction-pending status, and the start of BACO power-management exit timer fields.

## APIs And Data Defined

- The public macro API consists of generated bitfield constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros encode the least-significant bit position for a field, for example `BIF_CFG_DEV0_EPF3_0_COMMAND__BUS_MASTER_EN__SHIFT 0x2`.
- Mask macros encode the field bitmask in the target register width, for example `BIF_CFG_DEV0_EPF3_0_COMMAND__BUS_MASTER_EN_MASK 0x0004L`.
- This chunk has 1,059 visible `__SHIFT` macros and 1,070 visible `_MASK` macros under 387 register-comment markers. The mismatch is expected at chunk boundaries because the range starts after some EPF2 `DEVICE_CAP2` shifts and ends before the remaining `BIF_BACO_EXIT_TIMER1` masks.
- EPF2 and EPF3 macros dominate the chunk. EPF2 contributes the continuation of PCIe capability, MSI/MSI-X, AER, BAR, power budget, DPA, ACS, PASID, ARI, and RTR field definitions. EPF3 contributes a complete visible PCI config-function macro set from vendor/device/command/status fields through the same PCIe capability families.
- The non-EPF address blocks define BIF-wide or PCIe-port fields such as `PCIE_INDEX`, `PCIE_DATA`, `BIOS_SCRATCH_*`, `DRIVER_SCRATCH_*`, `FW_SCRATCH_*`, `DN_PCIE_*`, `EP_PCIE_*`, `BUS_CNTL`, `INTERRUPT_CNTL`, `BIF_DOORBELL_CNTL`, `BIF_DOORBELL_INT_CNTL`, `BACO_CNTL`, and `BIF_BACO_EXIT_*`.

Major visible field families include:

- Standard PCI configuration fields: vendor/device IDs, command/status bits, revision/class fields, BARs, ROM BAR, capability pointer, interrupt line/pin, and vendor-specific capability headers.
- PCIe capability fields: device/link capabilities and controls, link status, MSI and MSI-X configuration, AER uncorrectable/correctable status/mask/severity fields, header/TLP prefix logs, resizable BAR controls, power budgeting, DPA substates, ACS, PASID, ARI, and RTR timing data.
- Downstream and endpoint PCIe control: error reporting disable/clear bits, AER timeout controls, RX ignore/error controls, link speed strap enables through Gen5, link bandwidth notification controls, LTR message handling, PME, TX requester ID, and DVSEC privilege controls.
- BIF system controls: indexed PCIE access registers, BIOS/SBIOS/driver/firmware scratch registers, GFX MMIO register CAM mapping, bus control flags, interrupt dummy-read and ring-buffer ordering controls, CLKREQB pad controls, doorbell monitor/interrupt controls, framebuffer read/write enables, and pending VF transaction masks.
- BACO controls: enable/power-off/mode/auto-exit bits, power-good status, RCU config-done, and partial BACO exit timer fields.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow only through code that includes this header and uses the constants in register read/modify/write paths.

Typical consuming flow is:

1. AMDGPU/NBIO source includes this generated `*_sh_mask.h` header with a matching offset header for NBIO 4.3.0.
2. Register helpers read a 16-bit or 32-bit PCIe/NBIO register value from MMIO, indirect PCIe config space, or an indexed register aperture.
3. Callers isolate a field with `<REGISTER>__<FIELD>_MASK` and shift by `<REGISTER>__<FIELD>__SHIFT`, or build an update value by shifting data and applying the mask.
4. The resulting value controls PCIe capabilities, error reporting, interrupts, link behavior, doorbells, scratch state, BACO state, or related NBIO hardware features.

Because this is a generated mask header, the branch decisions are in external C files. A wrong mask or shift can still change those decisions indirectly, for example by misreading an interrupt status bit, enabling a PCIe control bit at the wrong position, or polling the wrong BACO status field.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware reads or writes.
- Its constants are compile-time data used to interpret and update mutable hardware register state.
- State affected by consumers includes PCIe function configuration for EPF2/EPF3, MSI/MSI-X enable and masking state, AER status/mask/severity state, link training/status information, DPA and power budgeting fields, ACS/PASID/ARI routing capabilities, endpoint/downstream error policy, scratch registers shared among BIOS/driver/firmware, interrupt generation and clear bits, doorbell monitor interrupts, BIF framebuffer access enables, VF transaction pending status, and BACO entry/exit control.
- Many registers have paired status/clear/disable/enable fields in the same word, especially `EP_PCIE_INT_STATUS`, `PCIE_ERR_CNTL`, and `BIF_DOORBELL_INT_CNTL`. Consumers must preserve unrelated fields during read/modify/write operations.
- Several visible fields are full-register masks such as scratch registers and header logs (`0xFFFFFFFFL`), while many PCI config fields are 16-bit masks. The macro values encode register width assumptions that callers rely on.

## Dependencies

- This header depends on the matching NBIO 4.3.0 offset/address definitions to identify where each register lives; this file only defines field layout.
- Consumers are expected to be AMDGPU NBIO, PCIe, interrupt, RAS, doorbell, SR-IOV, BACO, and power-management code that uses AMD register helper macros or direct mask/shift operations.
- PCIe semantics come from the hardware register map and PCIe capability layout: MSI/MSI-X, AER, ACS, PASID, ARI, DPA, power budgeting, link controls, and device capabilities have standard or AMD-specific meanings outside this chunk.
- The visible `addressBlock` comments show generated source database groupings such as `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, `nbio_nbif0_rcc_ep_dev0_BIFDEC1`, and `nbio_nbif0_bif_bx_BIFDEC1`.
- Neighbor chunks define the start of the EPF2 block before line 14946 and the rest of BACO and later BIF fields after line 17473.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit error in a mask or shift can silently misprogram PCIe/NBIO hardware while still compiling cleanly.
- Shift and mask pairs must stay aligned by field name. Automated checks must account for the chunk starting after several `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP2__*__SHIFT` definitions and ending before several `BIF_BACO_EXIT_TIMER1__*_MASK` definitions.
- The generated naming convention is part of the API. Token-pasting register helpers and table initializers may depend on exact prefixes such as `BIF_CFG_DEV0_EPF3_0_`, `EP_PCIE_`, `DN_PCIE_`, and suffixes such as `__SHIFT` and `_MASK`.
- EPF2 and EPF3 contain highly repetitive PCIe capability layouts. Copy/paste or generator drift between functions can be hard to detect because many field names and masks are intentionally identical except for the endpoint-function number.
- Some fields are write-one-to-clear, write-enable, disable, status, or strap-derived controls. The header does not encode access type, reset value, side effects, or whether fields are read-only, so consumers must get those semantics from hardware documentation or existing driver patterns.
- Full-width scratch and log masks are intentional. Duplicate `0xFFFFFFFFL` masks are not evidence of aliasing bugs.
- PCIe error and interrupt controls have high operational risk: misusing `*_DIS`, `*_CLR`, `*_STATUS`, or `*_INT_EN` fields could hide errors, fail to clear interrupts, or route events to the wrong interrupt path.
- BACO fields affect power-state transitions. This chunk ends before all `BIF_BACO_EXIT_TIMER1` masks are visible, so local-only edits or validators can leave that register definition incomplete.

## Unresolved Cross-Chunk References

- Lines before 14946 contain the beginning of `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP2`, including the matching shifts for the first visible masks in this chunk.
- Lines after 17473 contain the remaining `BIF_BACO_EXIT_TIMER1` masks, later BACO exit timers, memory type controls, and the rest of the generated header.
- The matching offset header for NBIO 4.3.0 is outside this chunk and is required to resolve register addresses.
- The C code that consumes these macros is outside the requested range, so actual access width, read/write order, polling loops, and register side-effect handling cannot be verified here.
- The generator or ASIC register database that produced this header is not visible in the chunk, so reset values, access permissions, and field descriptions remain external.
