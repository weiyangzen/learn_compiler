# Chunk Research: chunk_509c161d96c4_0024

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`, lines 56214-58654.

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header segment. It contains 2,132 `#define` macros over 2,441 lines. The exposed API is entirely preprocessor constants, with no functions, structs, enums, storage, or executable C control flow.

The macros follow the generated naming pattern:

- `BIF_CFG_<device/function/register>__<field>__SHIFT`
- `BIF_CFG_<device/function/register>__<field>_MASK`

Consumers use these constants with register read/modify/write helpers from other AMDGPU code to extract, clear, and encode bitfields in PCIe/NBIO configuration registers.

## Register Families Covered

The chunk begins in the middle of `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP`, carrying only the trailing fields visible in this range: captured slot power scale and FLR capability plus several `DEVICE_CAP` masks.

It then covers the remainder of the `DEV0_EPF7_0` PCIe capability/configuration area:

- PCIe device control/status and link capability/control/status registers, including payload size, read request size, error enables, FLR initiation, ASPM/link power management, retraining, bandwidth notification, and link status fields.
- PCIe capability 2/control 2/status 2/link 2 fields, including completion timeout, ARI, atomics, IDO, LTR, OBFF, 10-bit tags, emergency power reduction, target link speed, link equalization, speed disable, compliance preset/de-emphasis, and autonomous speed disable fields.
- MSI and MSI-X capability registers: capability list IDs, next pointers, MSI enable and multiple-message fields, 64-bit and per-vector mask support, message address/data fields, mask and pending vectors, MSI-X table/PBA offsets and BAR indicators.
- Vendor-specific enhanced capability registers.
- Advanced Error Reporting registers, including uncorrectable status/mask/severity, correctable status/mask, AER capability/control, header logs, and TLP prefix logs.
- PCIe BAR enhanced capability registers for BAR1 through BAR6, including BAR implemented flags, size-supported fields, resize controls, and BAR index fields.
- Power budget, dynamic power allocation, ACS, PASID, and ARI enhanced capability registers.

At line 56974 the address block changes to `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`. The chunk then defines the `DEV1_EPF0_0` register bitfields from the beginning of that endpoint/function configuration space:

- Standard PCI configuration header fields: vendor/device ID, command, status, revision/class code fields, cache line, latency, header type, BIST, BAR1-BAR6, CardBus CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor, power management, USB-related `SBRN`, `FLADJ`, and `DBESL_DBESLD` capability fields.
- PCIe capability registers analogous to `DEV0_EPF7_0`: device/link capability, control, status, second-generation capability/control/status, MSI/MSI-X, vendor-specific enhanced capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, LTR, ARI, data link feature, and 16 GT/s PHY capability fields.
- Virtual Channel registers for port VC capability/control/status and VC0/VC1 resource capability/control/status.
- Secondary PCIe extended capability fields: link control 3, lane error status, and lane equalization control for lanes 0-15.
- 16 GT/s lane equalization and parity mismatch status fields for lanes 0-15.
- PCIe margining capability fields: port capability/status and per-lane margining control/status for lanes 0-15.

The chunk ends just after the next address block begins, `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, with complete `VENDOR_ID` and `DEVICE_ID` shift/mask pairs and only the first visible `COMMAND` field shift (`IO_ACCESS_EN__SHIFT`).

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register order, grouped by comments naming each register and address block. Semantically, the data flow in users of this header is:

1. Include this header together with matching offset headers and AMDGPU register access helpers.
2. Read a hardware register or prepare a register value.
3. Use a `*_MASK` to isolate or clear a field.
4. Use a matching `*_SHIFT` to decode or encode that field.

The correctness of downstream control flow depends on each `SHIFT` matching its companion `MASK` and the matching register address from other generated headers.

## State And Side Effects

This file defines compile-time constants only. It does not allocate state or directly mutate hardware. The represented state is external hardware/PCIe configuration state in NBIO BIF configuration registers.

Important visible state classes include:

- Error state and policy: correctable/uncorrectable/fatal error status, masks, severities, AER logging, ECRC generation/checking, and TLP prefix logging.
- Link state and policy: negotiated/current speed and width, retraining, link disable, equalization, 16 GT/s status, lane errors, lane margining, and DRS/autonomous bandwidth fields.
- Capability advertisement and enablement: FLR, MSI/MSI-X, ARI, ACS, PASID, LTR, OBFF, atomics, 10-bit tags, DPA, power budget, data link features, and vendor-specific capabilities.
- Address/resource state: BAR size support and resize controls, ROM base enable/address, MSI/MSI-X table and PBA BAR/offset fields.

## Dependencies

Visible dependencies are naming and generation contracts rather than C symbols:

- Register offsets and base addresses are not defined here; consumers must pair these masks with the corresponding `nbio_7_7_0_offset.h` or similar generated address headers.
- Field access depends on AMDGPU/NBIO helper macros or functions elsewhere, typically using `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or generated register accessor patterns.
- The bit layouts mirror PCI/PCIe capability structures, so semantic interpretation also depends on PCIe specification concepts such as MSI/MSI-X, AER, ACS, PASID, ARI, LTR, VC, DPA, DLF, 16 GT/s PHY, and lane margining.
- The `DEV0_EPF7_0`, `DEV1_EPF0_0`, and `DEV1_EPF1_0` prefixes encode hardware endpoint/function instances; code must use the prefix matching the actual NBIO device/function being accessed.

## Risks

- Boundary risk: the chunk starts inside `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP`, so a merged report must combine this with the previous chunk to describe the full `DEVICE_CAP` register.
- Boundary risk: the chunk ends inside `BIF_CFG_DEV1_EPF1_0_COMMAND`; only `IO_ACCESS_EN__SHIFT` is visible, while the rest of the command field shifts/masks are in the next chunk.
- Copy/paste risk is high because many capability blocks repeat across endpoint/function prefixes. A consumer using a `DEV0_EPF7_0` mask with a `DEV1_EPF0_0` offset, or mixing lane numbers, could silently manipulate the wrong field.
- Width risk: many masks use `L` suffixes and include 32-bit high bits such as `0x80000000L`; code should use unsigned 32-bit register types consistently to avoid signedness surprises.
- Register access risk: status fields such as PCIe/AER error bits may have write-one-to-clear or hardware-updated behavior in the actual register, but this header only exposes masks. Correct access semantics must come from the register specification and calling code.
- Capability enable risk: fields for FLR, link retrain/disable, ARI, ACS, PASID, MSI/MSI-X, DPA, and equalization can affect device visibility, interrupt routing, isolation, power, or link stability when written by consumers.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the beginning of `BIF_CFG_DEV0_EPF7_0_DEVICE_CAP` and likely the address block context for `DEV0_EPF7_0`.
- The following chunk is needed for the rest of `BIF_CFG_DEV1_EPF1_0_COMMAND` and the continuation of the `DEV1_EPF1_0` address block.
- Offset definitions for all registers in this range are outside this `_sh_mask.h` chunk and must be resolved from companion generated offset headers.
- Any driver behavior using these macros is outside this chunk; no call sites or register access sequences are visible here.
