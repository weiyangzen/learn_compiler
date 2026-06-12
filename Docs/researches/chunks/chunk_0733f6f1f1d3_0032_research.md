# Chunk Research: chunk_0733f6f1f1d3_0032

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 76499-78926

## Scope

This chunk is a preprocessor macro slice of the generated AMD NBIO 4.3.0 register field header. It contains no C functions, types, inline helpers, conditionals, or executable statements. The exposed API is the set of `#define` symbols naming bit shifts and masks for PCI/PCIe configuration-space register fields.

The range starts in the middle of the `BIF_CFG_DEV0_EPF0_VF13_1_STATUS` register mask list, covers the rest of the `BIF_CFG_DEV0_EPF0_VF13_1` virtual-function block, fully covers `BIF_CFG_DEV0_EPF0_VF14_1` and `BIF_CFG_DEV0_EPF0_VF15_1`, and then begins the `BIF_CFG_DEV0_EPF1_1` physical-function block through part of its `LINK_CNTL` masks.

## APIs And Symbols

The API surface is approximately 2,142 macro definitions. Each field generally has paired symbols:

- `...__FIELD__SHIFT`: bit offset for encoding or decoding a register field.
- `...__FIELD_MASK`: bit mask for isolating the field.

The visible register groups are:

- Tail of `BIF_CFG_DEV0_EPF0_VF13_1_STATUS`, then VF13 config header and capability fields: revision, class code, cache/latency/header/BIST, BARs, CIS pointer, adapter IDs, ROM base, capability pointer, interrupt routing, min/max latency, PCIe capability, device/link capability/control/status, MSI, MSI-X, vendor-specific extended capability, AER, ARI, and RTR timing data.
- Full `BIF_CFG_DEV0_EPF0_VF14_1` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf14_bifcfgdecp`, with the same virtual-function PCIe capability shape as VF13.
- Full `BIF_CFG_DEV0_EPF0_VF15_1` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp`, again mirroring VF13/VF14.
- Beginning of `BIF_CFG_DEV0_EPF1_1` under address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, covering base PCI config fields, vendor capability list, writable adapter ID, PMI capability/status-control fields, PCIe capability/device fields, link capability, and the first part of link control.

Notable field families:

- PCI command/status: I/O, memory, bus-master, SERR, interrupt disable, readiness, capability list, abort/parity/error flags.
- Identification/classification: vendor/device ID, revision ID, programming interface, subclass, base class, header type.
- Resource registers: six BAR masks, ROM base with validation fields, CardBus CIS pointer, subsystem/vendor IDs.
- PCIe device/link capability: max payload/read request, FLR, relaxed ordering, no-snoop, completion timeout, atomic operations, LTR, OBFF, link speed/width, ASPM/PM support, link bandwidth notifications.
- Interrupt capabilities: MSI and MSI-X capability list/control, MSI message address/data/mask/pending registers, MSI-X table and PBA offsets/BIR fields.
- Error reporting: AER uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- Virtualization-related capability fragments: ARI enhanced capability/list/cap/control fields.
- Reset timing data: RTR reset, data-link-up, FLR, D3hot-to-D0 timing, plus valid bit.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is purely textual C preprocessing: downstream code can reference these macros when composing register read/modify/write operations or decoding register values.

The only ordering dependency visible in the text is structural: comment headers group fields by register, and address-block comments delimit generated register namespaces. The compiler does not enforce those groups.

## State Model

No storage is declared or mutated here. The macros describe hardware register state external to this file:

- `_SHIFT` values indicate where a field begins inside a 16-bit or 32-bit PCI config register.
- `_MASK` values indicate the field width and legal bit positions.
- Some mask names are semantically status bits, enables, controls, capabilities, or log data, but this header does not define read/write policy, reset values, side effects, or access width.

The repeated VF13/VF14/VF15 layouts imply three adjacent SR-IOV-style virtual function PCIe config spaces with consistent field encodings. The later EPF1 block is a separate endpoint-function namespace and has a different early capability layout, including vendor and PMI capability registers before its PCIe capability block.

## Dependencies

This chunk depends on the surrounding generated header conventions:

- Symbol naming follows `BIF_CFG_DEV0_EPF..._REGISTER__FIELD_(SHIFT|MASK)`.
- It must be included by C sources that know the corresponding register addresses from companion offset/header files; this file only provides field shifts and masks.
- Consumers likely combine these symbols with AMD register access helpers and Linux DRM AMDGPU NBIO/PCIe setup code elsewhere in the tree.
- Correct interpretation depends on PCI/PCIe config-space semantics, especially MSI/MSI-X, PCIe capability structures, AER, ARI, and power-management capability layouts.

There are no local includes, macro functions, or definitions in this slice that calculate values from other macros.

## Risks

- The range begins mid-register at line 76499: `BIF_CFG_DEV0_EPF0_VF13_1_STATUS` shift definitions and earlier masks are outside this chunk. Any per-register summary for VF13 status needs the preceding chunk.
- The range ends mid-register at line 78926: `BIF_CFG_DEV0_EPF1_1_LINK_CNTL` continues after this chunk, so this report cannot claim the full EPF1 link-control field set.
- Because these are generated constants, manual edits are high risk. A single wrong mask or shift would silently corrupt hardware register programming or decoding in consumers.
- Several registers expose control bits with hardware side effects when written by consumers, such as `INITIATE_FLR`, link disable/retrain, MSI/MSI-X enables, error masks, ECRC controls, and PME controls. The header itself does not encode safety sequencing.
- The repeated VF13/VF14/VF15 blocks are nearly identical; copy-generation drift would be hard to catch visually without comparing against the authoritative register database or adjacent generated headers.
- Numeric suffixes like `1` and prefixes like `EPF0_VF15` are part of the hardware namespace. Consumers must not infer equivalence across EPF0 virtual functions and EPF1 physical function without checking matching address definitions.

## Unresolved Cross-Chunk References

- Preceding chunk: needed for the start of `BIF_CFG_DEV0_EPF0_VF13_1_STATUS`, likely including the register comment and the earlier `_SHIFT` definitions/masks for readiness, interrupt status, capability-list, PCI 66 MHz capability, and possibly command/device identification fields for VF13.
- Following chunk: needed for the remainder of `BIF_CFG_DEV0_EPF1_1_LINK_CNTL`, and likely subsequent EPF1 link status, PCIe extended capability, interrupt, vendor-specific, and error-reporting registers.
- Companion address/offset header: required to map these field masks to actual register offsets. This chunk only states bit positions.
- Runtime consumers: register access code elsewhere determines whether fields are read-only, write-one-to-clear, write-one-to-set, or require protected sequencing. None of that policy is visible in this macro-only slice.
