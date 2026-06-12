# Chunk Research: chunk_29d4b980fdd1_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`  
Line range: 1-2469

## Scope

This chunk is the opening portion of an AMD NBIF 6.3.1 generated register shift/mask header. It contains the license block, include guard `_nbif_6_3_1_SH_MASK_HEADER`, and 2,123 `#define` entries that expose bit shifts and masks for NBIF PCI/PCIe configuration-space registers. It contains no functions, structs, enums, executable code, or inline helpers.

## APIs and Data Surface

The public surface is a large macro API. Each register field is represented by paired macros named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk starts with `IRQ_BRIDGE_CNTL` masks in address block `nbif_bif_cfg_dev0_rc_bifcfgdecp`. Those macros cover bridge control bits such as parity response, SERR, ISA/VGA decode, master-abort mode, secondary bus reset, fast back-to-back enable, discard timer fields, and discard-timer SERR enable.

Most of the chunk covers `nbif_bif_cfg_dev0_epf0_bifcfgdecp`, the physical function 0 endpoint function 0 configuration block. It defines masks for conventional PCI configuration registers and many PCIe capabilities:

- Identity and class/header fields: vendor ID, device ID, revision ID, programming interface, subclass, base class, cache line, latency, header type, BIST, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- BAR and ROM fields: six base address registers, ROM enable/validation/base fields, resizable BAR capability/control registers for BAR1-BAR6, and VF resizable BAR capability/control registers.
- Command/status controls: I/O, memory, bus mastering, SERR, interrupt disable, readiness, interrupt status, capability-list presence, parity/abort/system-error status, and DEVSEL timing.
- Power management: PM capability list, PM capability fields, PM status/control, PCIe power budget capability/data, and dynamic power allocation capability/status/control and per-substate power allocation.
- PCIe core capabilities: PCIe capability header, device capability/control/status, link capability/control/status, Device Cap/Control/Status 2, Link Cap/Control/Status 2, Link Control 3, link status for 16GT and 32GT, data-link feature capability/status, and physical-layer 16GT enhanced capability fields.
- Interrupt capabilities: MSI and MSI-X list/control/address/data/mask/pending fields, including 64-bit MSI variants.
- Extended capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, power budget, DPA, secondary PCIe, ACS, PASID, LTR, ARI, SR-IOV, DLF, PHY 16GT, margining, VF resize BAR, and 32GT link capabilities.
- Lane-repeated definitions: 8GT lane equalization controls for lanes 0-15, 16GT lane equalization controls for lanes 0-15, and lane margining control/status pairs for lanes 0-15.
- SR-IOV fields: capability/control/status, initial/total/active VF counts, function dependency link, first VF offset, VF stride, VF device ID, supported/system page size, VF BAR0-BAR5, and VF migration-state array offset.

The final part switches to address block `nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp` and starts the virtual function 0 macro set. It repeats the conventional config-space, PCIe capability, MSI/MSI-X, vendor-specific, and AER naming pattern with a `BIF_CFG_DEV0_EPF0_VF0_` prefix. This chunk ends in the middle of the VF0 `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS` register: lines 2445-2469 define all visible shift macros and the first seven mask macros through `UNEXP_CPL_STATUS_MASK`.

## Control Flow

There is no runtime control flow. Inclusion is controlled only by the normal C preprocessor include guard:

- Lines 22-23 open `_nbif_6_3_1_SH_MASK_HEADER`.
- The guard is not closed in this chunk because the source file continues far beyond line 2469.

Consumers use these constants for compile-time bit extraction and register composition, typically by masking a register value with `*_MASK` and shifting by `*_SHIFT`, or by constructing field values with the same pair.

## State and Semantics

This file does not own mutable state. The macros describe hardware register layout state external to the C program:

- Capability-list and extended-capability macros describe PCI/PCIe configuration-space topology through `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
- Control macros describe writable bits such as bus mastering, memory enable, link retrain, completion timeout disable, LTR enable, ACS controls, PASID enable, ARI controls, SR-IOV VF enable, MSI/MSI-X enable, and DPA controls.
- Status macros describe hardware/firmware-reported state such as PCI error bits, link training and negotiated speed/width, AER correctable/uncorrectable status, DPA substate status, lane error/parity mismatch, margining status, and 16GT/32GT equalization completion.
- Full-width masks such as `0xFFFFFFFFL` are used for raw register payloads including BARs, serial-number words, header logs, TLP prefix logs, MSI masks/pending bits, and SR-IOV page-size/BAR fields.

## Dependencies

This chunk has no C include dependencies and does not reference symbols from other files. Its practical dependencies are external:

- Companion address/register-definition headers are needed to know register offsets and accessors; this file only provides shifts and masks.
- AMDGPU/DRM code that includes this header depends on exact macro names and bit positions matching the NBIF 6.3.1 hardware specification.
- The generated naming convention is shared with neighboring NBIF headers, so tooling may rely on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pattern.

## Risks and Edge Cases

- The chunk is entirely generated-style preprocessor data. Manual edits risk silent hardware misprogramming because a wrong shift or mask still compiles.
- Many fields are one-bit controls or status bits adjacent to multi-bit fields. Off-by-one shift errors or mismatched mask widths would be hard to catch without register-level validation.
- Some macro names intentionally contain repeated words, such as `...__MSIX_FUNC_MASK_MASK` and `...__RCV_ERR_MASK_MASK`, because the field name itself ends in `MASK`. Consumers must not simplify these names.
- Several lane and BAR groups are repetitive. Copy/paste drift between lane 0-15 or BAR1-BAR6 definitions would produce subtle per-lane/per-BAR behavior differences.
- The chunk boundary splits `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS`; users must combine this report with the next chunk before reasoning about the full VF0 AER status mask set.
- The include guard is opened but not closed in this line range, so this chunk alone is not a complete compilable header excerpt.

## Unresolved Cross-Chunk References

- The remainder of `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS` masks continues after line 2469.
- Later VF0 AER registers are expected after the split, likely including uncorrectable error mask/severity, correctable error status/mask, AER capability/control, and log registers following the PF0 pattern visible earlier in this chunk.
- The closing `#endif` for `_nbif_6_3_1_SH_MASK_HEADER` is outside this chunk.
- Register offset definitions, access macros, and call sites that use these masks are outside this file chunk.
