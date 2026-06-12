# Chunk Research: chunk_eca1317b48bb_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 1-2446

## Scope

This chunk is the opening portion of a generated AMDGPU NBIO 7.2.0 register shift/mask header. It contains the copyright/license banner, the `_nbio_7_2_0_SH_MASK_HEADER` include guard, and C preprocessor constants for PCI/PCIe root-complex configuration-space fields under `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and the beginning of `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`.

The content is declarative: every exported item is a `#define` for a field bit shift or field mask. There are no functions, structs, enums, inline helpers, includes, conditional feature branches, or executable statements in this line range.

## APIs And Macro Surface

The public API is a large global macro namespace following this pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position of a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted bit mask for the same field.

The first address block covers `BIF_CFG_DEV0_RC_*` from line 26 through line 1638. It is complete within this chunk and includes:

- Basic PCI config identity/header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class codes, cache/latency/header/BIST, BARs, ROM BAR, interrupt line/pin, and bridge control.
- Bridge aperture and bus-number fields: subordinate/secondary/primary bus numbers, I/O base/limit, memory base/limit, prefetchable base/limit, upper prefetchable registers, and high I/O base/limit.
- Power management capability registers: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, device/link/slot/root capability, control, and status registers, plus PCIe capability v2 fields for completion timeout, ARI, atomic operations, IDO, LTR, OBFF, DRS, 8 GT/s equalization, and reserved slot/status v2 registers.
- MSI and subsystem capability fields: MSI control, message address/data registers including 64-bit and extended data variants, SSID, MSI map, and vendor-specific enhanced capability registers.
- Virtual Channel capability fields: VC enhanced capability list, port VC capabilities/control/status, and VC0/VC1 resource capability/control/status.
- Device serial number and Advanced Error Reporting fields: serial-number dwords, AER capability list, uncorrectable/correctable error status/mask/severity, AER capability/control, header logs, root error command/status, source IDs, and TLP prefix logs.
- Secondary PCIe, ACS, Data Link Feature, 16 GT/s PHY, and margining enhanced capabilities, including repeated lane-specific macros for lanes 0-15.

The second address block starts at line 1639 for `BIF_CFG_DEV1_RC_*`. This chunk contains the DEV1 mirror of the same register families through most of `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS`, ending at line 2446. Visible DEV1 coverage includes:

- Basic PCI/bridge configuration and apertures.
- Power-management, PCIe device/link/slot/root, MSI, SSID, MSI-map, vendor-specific, VC, serial-number, and AER capability-list/register masks.
- The DEV1 `PCIE_UNCORR_ERR_STATUS` shift definitions and most of its mask definitions.

## Control Flow

There is no runtime control flow. The only preprocessing flow is the include guard:

- `#ifndef _nbio_7_2_0_SH_MASK_HEADER`
- `#define _nbio_7_2_0_SH_MASK_HEADER`

The chunk does not reach the closing `#endif`; that must appear in a later chunk. Apart from the guard, consumers see all macros unconditionally.

Conceptually, the file is ordered by hardware address blocks and then by register layout. For each register, all `__SHIFT` definitions precede corresponding `_MASK` definitions. Repeated lane groups are emitted in numeric lane order. DEV1 repeats DEV0 naming and layout with the device number changed in the macro prefix.

## State Model

This header holds no C state, but it describes hardware-visible state fields:

- PCI configuration state: command bits, status/error latches, class/header metadata, BAR/aperture registers, bridge controls, interrupt routing, and capability pointers.
- PCIe link/device state: payload/read-request sizing, tags, relaxed/no-snoop ordering, link speed/width, ASPM/power-management controls, retrain/link-disable controls, negotiated link status, data link active state, slot power/hotplug controls, and PME/root status.
- Error state: PCI status bits, PCIe device status bits, AER uncorrectable/correctable status/mask/severity bits, root error status, source IDs, header logs, and TLP prefix logs.
- Capability state: PM, PCIe, MSI, SSID, MSI map, vendor-specific, VC, device serial number, AER, secondary PCIe, ACS, DLF, 16 GT/s PHY, and margining capability registers.
- Per-lane state: equalization controls for 8 GT/s and 16 GT/s lanes 0-15, plus margining lane control/status fields for lanes 0-15 in DEV0.

The macros encode masks only; access width, address, reset value, read/write permissions, and side effects are not represented in this chunk.

## Dependencies

Visible dependencies are minimal:

- The file depends only on the C preprocessor and standard integer literal parsing.
- It has no `#include` dependencies in this range.
- Practical consumers must pair these shift/mask macros with register address definitions from sibling AMDGPU ASIC register headers, plus register access helpers elsewhere in the driver.
- The address block comments imply generation from AMD register metadata and tie the macros to NBIO/NBIF PCIe root-complex config-space layout.

The macro names are globally visible once included, so consumers depend on the exact generated naming convention and on the one-to-one relationship between `_SHIFT` and `_MASK` definitions.

## Risks And Edge Cases

- The file is generated-style data; manual edits can silently desynchronize fields from hardware documentation or from address/offset headers.
- Masks such as `0x80000000L`, `0xFFFFFFFFL`, and `0xFFF00000L` use a `L` suffix. Depending on compile target and expression context, consumers should avoid relying on signed interpretation of these values and should cast/use unsigned storage as needed.
- Register names that already contain `MASK` produce macros like `BIF_CFG_DEV0_RC_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. This is noisy but intentional under the generator convention; simplifying names would break consumers.
- DEV0 and DEV1 are near-duplicates. Any future correction must be applied consistently across both device blocks and probably across later DEV blocks, not only to one prefix.
- The chunk line range ends inside `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS`. A merged per-file analysis must reconcile the continuation of that register in the next chunk before treating DEV1 AER as complete.
- Several reserved registers are represented as full-width or 16-bit `RESERVED` masks. Code should not infer that all reserved bits are safe to write just because a full mask exists.
- The macros do not document read/clear, write-one-to-clear, sticky, reset, or privilege semantics. That behavior must come from hardware documentation or surrounding driver usage.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is not visible in this chunk.
- The DEV1 address block continues beyond line 2446. The final visible line is `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS__TLP_PREFIX_BLOCKED_ERR_STATUS_MASK`; the corresponding `POISONED_TLP_EGRESS_BLOCKED_STATUS` mask is implied by the visible shift at line 2430 but not present within this requested range.
- DEV1 AER continuation likely includes uncorrectable error mask/severity, correctable error fields, header/root/source logs, secondary PCIe, ACS, DLF, 16 GT/s PHY, margining, and any later NBIO address blocks, but those are outside this chunk.
- Actual register offsets, accessors, reset values, and call sites are outside this chunk and must be covered by sibling source/header research.
