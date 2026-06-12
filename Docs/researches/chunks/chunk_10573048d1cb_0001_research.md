# Chunk Research: chunk_10573048d1cb_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 1-2432

## Scope

This chunk is the opening portion of a very large generated AMD NBIO 6.1 register bitfield header. It contains the copyright/license block, starts the `_nbio_6_1_SH_MASK_HEADER` include guard, and then defines C preprocessor macros for register field shifts and masks.

The chunk covers two address blocks:

- `nbio_pcie_pswuscfg0_cfgdecp`, beginning at line 25 and running through the root/bridge-side PSWUSCFG0 PCI/PCIe capability definitions.
- `nbio_nbif_bif_cfg_dev0_epf0_bifcfgdecp`, beginning at line 1617 and covering the beginning of BIF device 0 endpoint function 0 configuration masks up to the `BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL` section header at the chunk boundary.

## APIs And Exports

The exported surface is entirely macro based. For each register field, the file provides one or both of:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset used before insertion or after extraction.
- `<REGISTER>__<FIELD>_MASK`, the mask used to isolate the field in a register value.

There are no functions, structs, enums, inline helpers, or runtime symbols in this chunk. Consumers are expected to combine these macros with register offset macros from companion generated headers and with AMDGPU register access helpers elsewhere in the driver.

Major macro families in this chunk include:

- `PSWUSCFG0_*`: PCI bridge/root-port configuration fields, including vendor/device IDs, command/status, revision/class fields, bus numbering, I/O and memory windows, interrupt fields, bridge control, power management, PCIe capability, MSI, subsystem ID, MSI map, vendor-specific extended capability, virtual channel capability, device serial number, AER, secondary PCIe capability, lane equalization, ACS, multicast, LTR, ARI, L1 PM substates, and ESM capability masks.
- `PCIE_*`: shared capability sections inside the PSWUSCFG0 block, such as multicast overlay BARs, L1 PM substate controls, and ESM capability/control/status fields.
- `BIF_CFG_DEV0_EPF0_0_*`: endpoint function 0 configuration fields, covering the standard PCI config header, BARs, ROM BAR, capability pointers, MSI/MSI-X, PCIe capability, VC, device serial number, AER, TLP header/prefix logs, and the start of BAR extended capability definitions.

## Control Flow

There is no executable control flow. The only ordering is declaration order:

1. License and include guard.
2. PSWUSCFG0 address-block comments and mask/shift macros for each register in PCI config-space order.
3. Repeated PCIe extended-capability groups, with each group exposing a capability-list header followed by capability-specific fields.
4. BIF endpoint address-block comments and similarly ordered mask/shift macros for device/function configuration space.

At compile time, C source files that include this header use macro expansion to build masks, extract fields, or program hardware register fields. Runtime sequencing, read/modify/write policy, and side-effect handling are not encoded in this header.

## State Model

The state represented here is hardware register state, not software state. Important represented state categories include:

- PCI command/status bits controlling I/O access, memory access, bus mastering, parity/SERR behavior, interrupts, and error flags.
- PCI identity and classification fields: vendor ID, device ID, revision, programming interface, subclass, base class, subsystem vendor, and subsystem ID.
- Bridge/root-port aperture state for PSWUSCFG0: primary/secondary/subordinate buses, I/O base/limit, memory base/limit, prefetchable memory windows, and bridge IRQ/control fields.
- Endpoint BAR and ROM BAR fields in the BIF block, represented as full 32-bit base-address masks for standard BAR registers.
- Power-management and PCIe capability state: power state, PME enable/status, max payload/read request sizes, relaxed ordering, no-snoop, FLR, link capabilities/control/status, Gen3+ link equalization fields, LTR, ARI, ACS, and L1 substate controls.
- Interrupt delivery state: legacy interrupt line/pin, MSI address/data/mask/pending fields, MSI map registers, and MSI-X table/PBA descriptors.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, ECRC controls, TLP header logs, and TLP prefix logs.
- Extended speed-mode state in `PCIE_ESM_*`, especially dense per-speed capability bitmaps from approximately 8.0G through 28.0G.

Many status fields are likely read-only or write-one-to-clear in hardware terms, but this chunk only gives bit positions and does not define access semantics.

## Dependencies And Integration

This header has no textual `#include` dependencies in the chunk. It depends conceptually on:

- Companion register-address headers for NBIO 6.1, likely defining register offsets and instance addresses for the same register names.
- AMDGPU/DRM register access helpers that perform MMIO/SMN/config-space reads and writes using these masks.
- PCIe and PCI configuration-space semantics for interpreting standard fields.
- The surrounding include guard, whose closing `#endif` is outside this chunk because the source file continues for many later chunks.

The `L` suffix on mask constants means consumers receive `long` constants. That matches the generated AMD header style, but downstream code must still avoid accidental signedness or width surprises when combining these masks with 32-bit register values.

## Risks

- This is generated register metadata; hand edits would be high risk because one wrong shift or mask silently corrupts hardware programming.
- Several registers represent side-effecting hardware status, enable, reset, FLR, link retrain, equalization, interrupt, and error bits. The masks alone are not sufficient to determine safe write policy.
- Reserved fields are exposed for some registers. Consumers should not program reserved masks unless the relevant hardware programming guide explicitly allows it.
- Repetitive lane and ESM capability definitions are easy to misread during manual review. The lane equalization macros repeat the same field layout for lanes 0-15, and ESM capability registers map many nearby speed names to individual bits.
- The chunk boundary cuts the BIF BAR extended capability area at `BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL`; the associated field macros and subsequent BAR6/power-budget definitions are outside this chunk.
- The open include guard and incomplete source-file context mean duplicate names, later address blocks, and final guard closure must be validated by later chunks.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_nbio_6_1_SH_MASK_HEADER` is outside this chunk.
- `BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL` begins at the chunk boundary; its field definitions continue in the next chunk.
- Later BIF endpoint capability groups, additional device/function blocks, and any repeated NBIO/PCIE register families are not visible here.
- Register offset definitions for these masks are not present in this file chunk and must be correlated with companion `*_d.h` or related generated ASIC register headers.
- Runtime users of these macros are not visible in this chunk, so actual read/write ordering, locking, and hardware-generation selection must be researched in AMDGPU NBIO/PCIe implementation files.
