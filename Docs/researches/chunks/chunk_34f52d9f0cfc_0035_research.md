# Chunk Research: chunk_34f52d9f0cfc_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 83127-85550

## Scope

This chunk is a generated AMDGPU NBIO 7.2.0 register bitfield mask/shift header slice. It contains only C preprocessor `#define` constants and register-section comments. There are no functions, structs, enums, runtime branches, local includes, or executable statements in this range.

The chunk starts in the middle of `BIFPLR4_0_PCIE_ESM_CAP_1`, continues through late `BIFPLR4_0` PCIe extended-speed, data-link, margining, CCIX, and ESM lane-equalization fields, then switches at line 84183 into `// addressBlock: nbio_pcie0_bifplr5_cfgdecp`. From there it defines the beginning and most of the PCIe configuration decode bitfields for `BIFPLR5_0`, ending inside `BIFPLR5_0_PCIE_RP_PIO_SEVERITY`.

## APIs And Exports

The exported API is a large set of preprocessor macros named with the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions.
- `<REGISTER>__<FIELD>_MASK` for masks already aligned to the field position.

This line range contributes 2165 `#define` macros across 257 commented register sections.

Major `BIFPLR4_0` groups visible here:

- `BIFPLR4_0_PCIE_ESM_CAP_1` tail and `BIFPLR4_0_PCIE_ESM_CAP_2` through `BIFPLR4_0_PCIE_ESM_CAP_7`, exposing supported ESM data-rate bitfields. The visible range covers 10.3G through 32.0G in 0.1G increments, split into 32-bit capability words.
- Data Link Feature capability/status groups: `BIFPLR4_0_PCIE_DLF_ENH_CAP_LIST`, `BIFPLR4_0_DATA_LINK_FEATURE_CAP`, and `BIFPLR4_0_DATA_LINK_FEATURE_STATUS`.
- 16GT PHY capability/control/status fields: `BIFPLR4_0_PCIE_PHY_16GT_ENH_CAP_LIST`, `BIFPLR4_0_LINK_CAP_16GT`, `BIFPLR4_0_LINK_CNTL_16GT`, `BIFPLR4_0_LINK_STATUS_16GT`, local/RTM parity mismatch status registers, and per-lane 16GT equalization control for lanes 0-15.
- Margining capability, port status, and per-lane margining control/status for lanes 0-15.
- CCIX extended capability fields: cap-list/header fields, CCIX capability flags, required/optional ESM capabilities, ESM status/control, per-lane ESM equalization controls for 20GT and 25GT lanes 0-15, and CCIX transaction capability/control.

Major `BIFPLR5_0` groups visible here:

- Conventional PCI configuration-space fields: vendor/device IDs, command/status, revision/class codes, cache/latency/header/BIST, bus-number and base/limit windows, bridge controls, capability pointer, ROM base, and interrupt line/pin.
- Capability structures for vendor-specific data, power management, PCIe capability, MSI, SSID, MSI map, PCIe vendor-specific enhanced capability, virtual channels, device serial number, advanced error reporting, secondary PCIe capability, ACS, multicast, L1 PM sub-states, and DPC.
- PCIe device/link/slot/root control and status fields, including first- and second-generation capability/control/status groups.
- MSI message address/data masks and virtual-channel resource fields for VC0 and VC1.
- Advanced Error Reporting fields for uncorrectable/correctable status, masks, severities, AER capability/control, header log words, root error command/status, error source ID, and TLP prefix log words.
- Lane-level secondary PCIe controls and lane error/equalization fields for lanes 0-15.
- Access Control Services, multicast address/block/overlay registers, L1 PM sub-state capability/control, Downstream Port Containment capability/control/status, and Root Port PIO status/mask/severity fields.

Because these are macros, consumers use them by including this header; there is no object symbol linkage and no type checking beyond preprocessor substitution.

## Control Flow

There is no executable control flow. The compile-time structure is a flat ordered stream of generated definitions:

1. Finish `BIFPLR4_0_PCIE_ESM_CAP_1` by adding the last few shift macros and all masks for rates 8.0G-10.9G.
2. Emit additional ESM capability words for higher rates, each with sequential bit positions and matching single-bit masks.
3. Emit feature-specific `BIFPLR4_0` PCIe extended capability sections, including repeated lane sections for 16GT equalization, margining, CCIX 20GT equalization, and CCIX 25GT equalization.
4. Switch to the `BIFPLR5_0` address block and emit PCI/PCIe configuration-space bitfield definitions in capability-list order.
5. End the chunk in the middle of `BIFPLR5_0_PCIE_RP_PIO_SEVERITY`; its remaining masks continue after this chunk.

Ordering is not used by the C compiler, but it is semantically useful for generated-header review: the sections mirror hardware register/capability order, and repeated lane groups depend on consistent naming and bit layouts.

## State And Data Model

The represented state is hardware register layout metadata, not live software state. Each macro describes how to extract or place a hardware register field:

- `__SHIFT` values are small integer bit offsets, usually hexadecimal literals such as `0x0`, `0x10`, or lane-specific bit positions.
- `_MASK` values are field-width masks shifted into their register positions, with `L` suffixes on most 32-bit constants.
- Single-bit feature flags use one-hot masks. Multi-bit fields use contiguous masks such as `0x0000FFFFL`, `0x000F0000L`, `0xFFF00000L`, `0x03FF0000L`, or `0xE0000000L`.
- Repeated lane groups use the same field layout per lane. For example, 16GT lane equalization fields expose downstream/upstream component presets, and margining lane fields expose command, payload, result, sample count, error count, and software-ready fields.
- Repeated error groups use the same positions across status/mask/severity-style registers. Root Port PIO fields separate CFG, IO, and MEM completion classes at bit positions 0-2, 8-10, and 16-18.

The `BIFPLR4_0` portion models capability data for one PCIe link/root-port-like block. The `BIFPLR5_0` portion models a separate PCIe configuration decode address block, starting from standard PCI header fields and extending into PCIe enhanced capabilities.

## Dependencies

This chunk depends on the surrounding header for the include guard, file-level generation context, and adjacent macro continuity. It has no local `#include` dependencies.

External dependencies are implicit:

- Consumers must use the matching NBIO 7.2.0 register offset/name header to know which register address pairs with these masks and shifts.
- Driver code commonly combines these macros with AMDGPU register helpers such as field extraction/update macros, but those helpers are not defined in this chunk.
- Correct interpretation depends on PCI/PCIe, CCIX, ACS, MC, L1 PM sub-state, DPC, and AER register specifications. This chunk names fields but does not document behavioral semantics.

## Risks And Fragility

- The file is generated hardware metadata. Manual edits to a shift or mask can silently corrupt bitfield extraction/programming while still compiling.
- The chunk starts and ends mid-register-section: `BIFPLR4_0_PCIE_ESM_CAP_1` begins before line 83127, and `BIFPLR5_0_PCIE_RP_PIO_SEVERITY` continues after line 85550. A merge must preserve both halves to avoid incomplete section summaries.
- Repeated lane and capability-word blocks are vulnerable to one-off generator drift. A single mismatched lane index, shift, or mask may only affect one lane or one data-rate bit.
- Some fields use 16-bit-style masks such as `0xFFFFL`, while many others use full 32-bit masks. Consumers must not assume a uniform register width from the suffix alone.
- Register-section comments are nonsemantic to the compiler but important for generated-structure validation. Moving definitions across section comments can make audits misleading.
- Cross-generation similarity is high across `BIFPLR4_0` and `BIFPLR5_0` blocks; copy/paste comparisons can miss that these prefixes identify different hardware address blocks.

## Unresolved Cross-Chunk References

- Lines before 83127 define the start of `BIFPLR4_0_PCIE_ESM_CAP_1`, including shifts for 8.0G through 10.2G and nearby ESM header/status/control fields. Those are needed for a complete ESM capability summary.
- Lines after 85550 complete `BIFPLR5_0_PCIE_RP_PIO_SEVERITY` and likely continue with related Root Port PIO system-error/exception/logging fields. Those are needed to finish the DPC/RP PIO capability-family map.
- The header's include guard, license/banner, and generation provenance are outside this chunk.
- The corresponding offset header for `nbio_7_2_0` is needed to map these bitfields to register addresses; this chunk only provides masks and shifts.
- The final per-file merged report should reconcile this chunk with neighboring chunks so `BIFPLR4_0` and `BIFPLR5_0` are not treated as independent files or complete APIs based only on this slice.
