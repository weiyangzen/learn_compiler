# Chunk Research: chunk_0b1836b63945_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 26934-29363

## Scope

This chunk is a generated-style register field mask header segment for AMD NBIO 7.2.0 PCIe/BIFPLR register blocks. It contains preprocessor constants only: no functions, types, executable statements, or inline helpers. The visible API surface is the set of `#define` names consumed by driver code to encode and decode hardware register fields.

The chunk contains 2,170 `#define` entries: 506 under the `BIFPLR4_` prefix and 1,664 under `BIFPLR5_`. Most definitions appear as paired field constants:

- `...__FIELD__SHIFT` gives the bit offset.
- `...__FIELD_MASK` gives the field mask, generally with an `L` integer suffix.

## Register API Surface

The first lines are a partial continuation of `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT`; only the lane 4 DSP/USP 16GT TX preset masks are visible in this chunk. Complete `BIFPLR4_LANE_5_EQUALIZATION_CNTL_16GT` through `BIFPLR4_LANE_15_EQUALIZATION_CNTL_16GT` blocks follow, each exposing downstream and upstream 16GT TX preset fields at shifts `0x0` and `0x4`, with masks `0x0f` and `0xf0`.

The `BIFPLR4_PCIE_MARGINING_ENH_CAP_LIST`, `BIFPLR4_MARGINING_PORT_CAP`, and `BIFPLR4_MARGINING_PORT_STATUS` blocks expose PCIe margining enhanced-capability metadata and readiness bits. Per-lane `BIFPLR4_LANE_N_MARGINING_LANE_CNTL` and `BIFPLR4_LANE_N_MARGINING_LANE_STATUS` blocks cover lanes 0-15. Each lane has receiver number, margin type, usage model, and margin payload fields in both command/control and status form.

The `BIFPLR4_PCIE_CCIX_*` blocks describe a CCIX extended capability: capability-list linkage, vendor header fields, ESM capability support, required and optional ESM data-rate capability masks, ESM status, ESM control, and transaction capability/control bits. The CCIX ESM control block includes data-rate selectors, calibration request, enable, extended equalization phase timeouts, link reach target, retimer presence, and quick equalization timeout selection.

The `BIFPLR4_ESM_LANE_N_EQUALIZATION_CNTL_20GT` and `BIFPLR4_ESM_LANE_N_EQUALIZATION_CNTL_25GT` blocks cover lanes 0-15 at 20GT and 25GT. Each block mirrors the 16GT equalization shape with DSP and USP TX preset shift/mask pairs.

Line 27530 marks an address-block transition to `nbio_pcie0_bifplr5_cfgdecp`. The remainder of the chunk defines `BIFPLR5_` register fields for a PCI/PCIe bridge-like configuration space and extended capability chain:

- Base PCI config identity and command/status: vendor ID, device ID, command bits, status bits, revision/class code bytes, cache line, latency, header type, and BIST.
- Bridge window and interrupt controls: bus numbering, I/O base/limit, memory base/limit, prefetchable base/limit including upper dwords, ROM base, interrupt line/pin, IRQ bridge control, and extended bridge control.
- Capability headers and common capabilities: vendor capability, adapter ID, power-management capability/status, PCIe capability, MSI, SSID, MSI map, vendor-specific extended capability, VC capability/resource controls, and device serial number.
- PCIe device/link/slot/root capability and control/status registers, including Device Cap/Control/Status, Link Cap/Control/Status, Slot Cap/Control/Status, Root Control/Capability/Status, Device Cap2/Control2/Status2, Link Cap2/Control2/Status2, Slot Cap2/Control2/Status2.
- Advanced Error Reporting: extended capability list header, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, root error command/status, error source ID, and TLP prefix logs.
- Secondary PCIe extended capability: link control 3, lane error status, and lane 0-15 equalization controls.
- Access Control Services, multicast, L1 PM substate, Downstream Port Containment, Root Port PIO status/mask/severity/system-error/exception registers, and PIO header/prefix logs.
- PCIe ESM capability list, headers, status/control, and ESM capability bitmap registers. `BIFPLR5_PCIE_ESM_CAP_1` through the visible portion of `BIFPLR5_PCIE_ESM_CAP_7` map per-rate support bits from 8.0G upward.

## Control Flow

There is no C control flow in this chunk. The only sequencing is declaration order, which mirrors hardware register layout:

1. Complete the tail of the `BIFPLR4` PCIe/CCIX/margining/ESM field set.
2. Switch address block to `BIFPLR5`.
3. Enumerate standard PCI config registers.
4. Enumerate PCIe capability and extended-capability field definitions.
5. End mid-register inside `BIFPLR5_PCIE_ESM_CAP_7`.

Any runtime behavior is external: callers include this header and combine these masks/shifts with register read/modify/write helpers elsewhere in the AMDGPU driver.

## State and Data Semantics

The macros encode hardware state fields, not software-owned state. State categories visible here include:

- Link training and equalization state: per-lane TX presets, equalization phase status, link speed controls, link status, and ESM lane equalization at 20GT/25GT.
- PCI bridge configuration state: command enables, bus numbers, address windows, interrupt routing, bridge reset, VGA/ISA routing, parity/SERR behavior, and discard timer status.
- Capability metadata state: `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields used to walk PCI/PCIe capability structures.
- Power-management state: PME, ASPM/L1 substate capabilities and enables, common-mode restore timing, LTR thresholds, and power-on timing.
- Error-reporting state: PCI status bits, AER uncorrectable/correctable status/mask/severity, root error reporting, DPC trigger/status/source ID, Root Port PIO diagnostics, TLP header logs, and TLP prefix logs.
- Isolation/routing state: ACS capability/control, VC resources, multicast window and block controls, MSI/MSI map, and vendor-specific fields.

The mask/shift pair contract is consistent across the chunk: a field value must be shifted by the corresponding `__SHIFT` and masked by the corresponding `_MASK` before use in register writes, and register values must be masked then shifted down for decoding.

## Dependencies

This chunk depends on surrounding generated register headers for complete usability:

- Address constants are not in this `*_sh_mask.h` slice; consumers also need the matching offset/index header for actual register addresses.
- The visible macros are used by AMDGPU/NBIO/PCIe code through ordinary C preprocessor inclusion. There are no local includes or direct references in this chunk.
- Hardware meaning comes from AMD NBIO/PCIe/CCIX register specifications. The header does not validate field values, access permissions, write-one-to-clear behavior, or reset defaults.
- Naming continuity matters: register groups are identified by exact macro spelling such as `BIFPLR5_PCIE_UNCORR_ERR_STATUS__DLP_ERR_STATUS_MASK`. Callers rely on these generated names remaining stable.

## Risks

The chunk is highly repetitive and generated, so copy/paste or generator errors are the main risk. A wrong shift or mask would silently corrupt hardware register programming because no type system checks field widths.

Several fields represent status or error state, including PCI/AER/DPC/PIO status bits. The header only gives bit positions; external code must know whether a bit is read-only, write-one-to-clear, sticky, or side-effecting before writing through a mask.

The line range starts and ends in the middle of logical register families. A per-file report must merge adjacent chunks before making completeness claims for `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT` or `BIFPLR5_PCIE_ESM_CAP_7`.

Some masks use 16-bit, 32-bit, and full-width values with an `L` suffix. Consumers should avoid signed-width assumptions and should use the same integer type conventions as the rest of the AMD register access code.

## Unresolved Cross-Chunk References

The `BIFPLR4_LANE_4_EQUALIZATION_CNTL_16GT` block begins before this chunk. Its `LANE_4_DSP_16GT_TX_PRESET__SHIFT` and `LANE_4_USP_16GT_TX_PRESET__SHIFT` definitions are outside the requested range.

`BIFPLR4_LANE_0_EQUALIZATION_CNTL_16GT` through `BIFPLR4_LANE_3_EQUALIZATION_CNTL_16GT`, plus the preceding BIFPLR4 link status/parity/equalization context, are outside the lower boundary.

`BIFPLR5_PCIE_ESM_CAP_7` continues after line 29363. This chunk only includes shifts for `ESM_25P0G` through `ESM_26P5G`; later shifts and all visible masks for that register are in the next chunk.

The address and register-offset definitions corresponding to these shift/mask names are not present in this chunk and must be resolved from sibling AMD NBIO register definition headers.
