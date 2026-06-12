# Chunk Research: chunk_8414ba7e2443_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 29543-31998

## Scope

This chunk is a generated AMD NBIO 7.7.0 register-field header segment. It contains only preprocessor constants: 2,135 `#define` entries, almost entirely paired `__SHIFT` and `_MASK` macros for register fields. There are no C functions, structs, enums, inline helpers, storage objects, or executable control flow in this range.

The chunk starts in the middle of `RCC_STRAP0_RCC_BIF_STRAP2` mask definitions and ends in the middle of `BIF_CFG_DEV0_RC0_DEVICE_CAP`; adjacent chunks are required for the complete definitions of those two registers.

## API Surface

The public API exposed by this chunk is the macro namespace consumed by AMDGPU/NBIO register access code. Callers use names of the form:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field mask.

Major register families visible here:

- `RCC_STRAP0_RCC_BIF_STRAP*`: BIF-wide strap bits for VLINK timers, ASPM/L1 behavior, power-brake timing, Gen5 enable/disable straps, and PHY 32 GT support.
- `RCC_STRAP0_RCC_DEV0_PORT_STRAP*`: downstream device/port straps for ARI, ACS, AER, DSN, ECRC, Gen2/Gen3/Gen4 capability, latency, payload width, MSI/MSI-X, LTR, OBFF, DPA, ATS/PRI/PASID/TPH, alternate protocol, modified TS, RTR, FLR, hot reset, ACS capability vectors, and SR-IOV/ATS-related fields.
- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP0_RCC_DEV0_EPF1_STRAP*`: endpoint-function straps for physical and virtual function capabilities, device IDs, subsystem IDs, MSI/MSI-X, AER, PASID, ATS, PRI, SR-IOV BAR aperture and VF layout, DPA, FLR, PME, and request retry behavior.
- `RCC_EP_DEV0_0_*`, `RCC_DWN_DEV0_0_*`, and `RCC_DWNP_DEV0_0_*`: endpoint/downstream PCIe control fields for error reporting, hidden config decode, RX/TX behavior, LTR, DPA substates, requester IDs, link speed straps, AER status/timer bits, and downstream link notifications.
- `RCC_DEV0_EPF0_0_*` and `RCC_DEV0_0_*`: RCC device-level controls for invalid SR-IOV access logging, doorbell aperture enable, config aperture sizing, BACO request disable, VDM support, margining parameters, GPUIOV region selection, host VM enable, console IOV mode, peer register/FB aperture mappings, bus/devfn lists, requester ID restore, LTR switch latency, and arbitration.
- `BIF_BX0_*`: BIF bridge block controls for indirect access, bus coherency, reset, MM-to-config access, interrupt behavior, CLKREQ/PERST/PX/power-break pads, feature gates, doorbell handling, frame-buffer access, BACO, address LUTs, HDP flush remap, BIF ring-buffer control, mailbox index, and GPUIOV config size.
- `BIF_BX_PF0_*`: physical-function BIF controls for BME status, atomic error logs, self-ring doorbell GPA aperture, HDP coherency flush/invalidate request and done bits per engine, pending transactions, LUT bypass, mailbox message buffers/control/interrupts, and VM/HV mailbox fields.
- `RCC_DEV0_EPF0_0_GFXMSIX_*`: four GFX MSI-X vector table entries plus pending bit array fields.
- `GDC0_*`: GDC/doorbell controls for SDP ports, MGCG/MGCG clock gating, doorbell ranges for SDMA/IH/VCN/RLC/CSDMA, ATDMA, doorbell fence control, S2A miscellaneous controls, NGDC power-gating controls, and PGMST control.
- `BIF_CFG_DEV0_RC0_*`: root-complex PCI/PCIe configuration-space fields for vendor/device IDs, command/status, revision/class, BARs, bus numbering, IO/memory/prefetch windows, bridge controls, power-management capability/status, PCIe capability header, and the beginning of device capability.

## Control Flow

There is no runtime control flow in this chunk. The generated macros encode bitfield layout data only. Runtime behavior occurs in other source files that combine these masks and shifts with register read/modify/write helpers.

The only structural ordering is declarative:

1. Register block comments identify address blocks, such as `nbio_nbif0_rcc_ep_dev0_BIFDEC1:1`, `nbio_nbif0_bif_bx_BIFDEC1:1`, and `nbio_nbif0_gdc_GDCDEC`.
2. Each register comment is followed by all visible field shift macros, then mask macros.
3. Several repeated register patterns describe arrays or per-engine bitmaps, such as DPA substate power allocation registers, GFX MSI-X vectors 0-3, `NBIF_GFX_ADDR_LUT_0` through `_15`, and HDP flush/invalidate bits for CP0-CP9, SDMA0-SDMA1, and reserved engines.

## State Model

This header declares symbolic views of hardware state; it does not own state. Important state categories represented by the fields include:

- Strap/configuration state: static or early-initialized PCIe feature straps, capabilities, link speed support, endpoint/downstream function capabilities, and SR-IOV layout.
- Error and interrupt state: AER timers and status bits, correctable/non-fatal/fatal/user/misc error interrupt enables/status, atomic unsupported-request logs, doorbell/RAS interrupt status/clear/disable fields, mailbox interrupt enables, and MSI-X pending bits.
- Power-management state: ASPM/L1/LDN timers, PME service timers, DPA substate power allocations, BACO enable/exit timers, clock request pads, power-break pads, GDC power-gating and clock-gating controls.
- Addressing and aperture state: config aperture base/size, XDMA lower/upper bounds, peer FB offsets, doorbell aperture bases/sizes, HDP flush addresses, BAR and bridge window fields, and address LUT entries.
- Virtualization state: GPUIOV region sizing, host VM enable, console IOV mode, VF offsets/strides, PF/VF doorbell/error controls, SR-IOV invalid-access status, BME status, VM/HV mailbox, and per-engine HDP flush/invalidate request bits.
- PCI/PCIe enumeration state: root complex config-space fields for command/status, class/revision, bus numbers, bridge IO/memory windows, PM capability, PCIe capability, and partial device capability.

## Dependencies

This chunk depends on the broader AMD generated register-header convention:

- Register address macros are expected to exist in a companion offset header, likely the matching `nbio_7_7_0_offset.h` or nearby generated NBIO headers.
- Accessor code is expected to use standard AMDGPU bitfield idioms such as applying `_MASK` and `__SHIFT` constants with register reads/writes, but those helpers are outside this chunk.
- Numeric values are hardware ABI data. The correctness contract is with NBIO 7.7.0 register specifications, not with local C logic.
- Address block comments connect these defines to specific NBIO decode blocks. The comments are not machine-enforced, so tooling that reconstructs register maps must parse macro names or companion manifests rather than relying only on comments.

## Risks

- Because this is generated hardware ABI data, any incorrect mask or shift can silently program the wrong hardware field. That is highest risk for control fields that affect reset, power, interrupts, error reporting, SR-IOV/IOV isolation, doorbell apertures, HDP coherency, and PCIe enumeration.
- The chunk contains many repeated patterns. Copy/generation drift in arrays such as MSI-X vectors, LUT entries, DPA substates, and per-engine HDP request/done bitmaps would be hard to detect by ordinary compilation because the macros still type-check as constants.
- Several fields intentionally expose reserved or `RSVD_ENG*` bits. Callers must not treat these as stable feature bits without matching hardware documentation.
- The first and last registers are partial in this line range. A merger that summarizes only this chunk could omit shift definitions for `RCC_STRAP0_RCC_BIF_STRAP2` or later mask/status fields for `BIF_CFG_DEV0_RC0_DEVICE_CAP`.
- Some field names encode policy inversions, such as `*_DIS`, `*_BYPASS`, `*_IGNORE_*`, and clear/status pairs. Register write code must preserve the polarity implied by the name and not assume set means enable.

## Unresolved Cross-Chunk References

- `RCC_STRAP0_RCC_BIF_STRAP2` starts before line 29543. This chunk only contains its trailing masks; the corresponding shifts and earlier masks are in the previous chunk.
- `BIF_CFG_DEV0_RC0_DEVICE_CAP` continues after line 31998. This chunk includes its shift macros and first mask only; the remaining masks and subsequent PCIe config registers are in the next chunk.
- Companion offset/address definitions are not visible in this header segment. Consumers need the matching register offset header to map these field macros to actual MMIO/config-space addresses.
- Runtime users of these macros are outside the chunk. The chunk alone cannot show which fields are actually read, written, preserved across read-modify-write, or treated as write-one-to-clear/status bits by driver code.
