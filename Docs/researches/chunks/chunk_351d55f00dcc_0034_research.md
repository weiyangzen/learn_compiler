# Chunk Research: chunk_351d55f00dcc_0034

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 80692-83126

## Scope

This chunk is part of a generated AMD NBIO 7.2.0 register shift/mask header. It contains only C preprocessor constants, not executable code. The exposed API is a large set of `#define` symbols with the naming form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these macros with MMIO/config-space register values to extract, compose, or test PCIe/NBIO bitfields.

The chunk starts in the middle of `BIFPLR3_0_PCIE_ESM_CAP_3` and ends in the middle of `BIFPLR4_0_PCIE_ESM_CAP_1`.

## API Surface

### BIFPLR3_0 ESM, Data Link, 16GT, Margining, and CCIX

Lines 80692-81631 continue the `BIFPLR3_0` register block:

- `BIFPLR3_0_PCIE_ESM_CAP_3` through `BIFPLR3_0_PCIE_ESM_CAP_7` define Equalization Shift Mode data-rate support bits. The visible range covers partial `CAP_3` fields for 14.0G-15.9G, then complete `CAP_4` 16.0G-18.9G, `CAP_5` 19.0G-21.9G, `CAP_6` 22.0G-24.9G, and `CAP_7` 25.0G-28.0G. Each rate has a one-bit shift and corresponding one-bit mask.
- `BIFPLR3_0_PCIE_DLF_ENH_CAP_LIST`, `BIFPLR3_0_DATA_LINK_FEATURE_CAP`, and `BIFPLR3_0_DATA_LINK_FEATURE_STATUS` define the Data Link Feature extended capability header and scaled-flow-control support/status fields.
- `BIFPLR3_0_PCIE_PHY_16GT_ENH_CAP_LIST`, `BIFPLR3_0_LINK_CAP_16GT`, `BIFPLR3_0_LINK_CNTL_16GT`, `BIFPLR3_0_LINK_STATUS_16GT`, local/RTM parity mismatch status, and `BIFPLR3_0_LANE_0_EQUALIZATION_CNTL_16GT` through `LANE_15` expose PCIe 16GT equalization capabilities and per-lane downstream/upstream TX preset fields.
- `BIFPLR3_0_PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, `MARGINING_PORT_STATUS`, and `LANE_0_MARGINING_LANE_CNTL/STATUS` through `LANE_15` expose PCIe lane margining controls and status fields. Each lane has receiver number, margin type, usage model, and payload fields, mirrored between control and status.
- `BIFPLR3_0_PCIE_CCIX_CAP_LIST`, headers, capability, required/optional ESM capability, ESM status/control, and `ESM_LANE_0_EQUALIZATION_CNTL_20GT/25GT` through `LANE_15` expose CCIX ESM operation. Important control fields include ESM data rates, perform calibration, enable, phase timeout selection, link reach target, retimer presence, and quick equalization timeout selection.
- `BIFPLR3_0_PCIE_CCIX_TRANS_CAP` and `BIFPLR3_0_PCIE_CCIX_TRANS_CNTL` end the visible `BIFPLR3_0` portion with transition capability/control reserved fields.

### BIFPLR4_0 PCI Bridge and PCIe Capability Space

Lines 81632-83126 start a new address block, `nbio_pcie0_bifplr4_cfgdecp`, and define `BIFPLR4_0` config-space masks:

- Basic PCI/bridge header registers: vendor/device IDs, command/status, class/revision, cache/latency/header/BIST, bus numbering, I/O and memory windows, prefetchable windows, bridge interrupt/control, vendor capability, adapter ID, and power management capability/status.
- PCIe standard capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP/CNTL/STATUS`, `LINK_CAP/CNTL/STATUS`, `SLOT_CAP/CNTL/STATUS`, `ROOT_CNTL/CAP/STATUS`, plus version 2 device/link/slot capability and control/status macros.
- MSI and SSID capability registers: MSI capability list/control, message address/data fields, subsystem ID capability, and MSI map capability/control.
- PCIe vendor-specific and virtual-channel extended capabilities: capability headers, vendor-specific payload words, port VC capabilities/control/status, and VC0/VC1 resource capability/control/status fields.
- Device serial number and Advanced Error Reporting: device serial number DW1/DW2, AER capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability control, TLP header logs, root error command/status, error source IDs, and TLP prefix logs.
- Secondary PCIe extended capability: link control 3, lane error status, and per-lane `PCIE_LANE_0_EQUALIZATION_CNTL` through `LANE_15` for downstream/upstream TX preset and RX preset hint fields.
- ACS, multicast, L1 PM substates, and DPC/RP PIO: ACS capability/control, multicast address/receive/block/overlay fields, L1 PM substate capability/control/timing fields, DPC capability/control/status/error source, RP PIO status/mask/severity/system-error/exception fields, and RP PIO header/prefix logs.
- `BIFPLR4_0_PCIE_ESM_CAP_LIST`, ESM headers, ESM status/control, and the beginning of `BIFPLR4_0_PCIE_ESM_CAP_1`, defining ESM support bits for 8.0G-10.8G within this chunk.

## Control Flow and State

There is no function-level control flow in this range. Runtime behavior is indirect: driver code includes this header, reads or writes NBIO/PCIe config registers, then uses these shift/mask constants to manipulate bitfields.

The represented hardware state includes:

- Supported PCIe/ESM link data rates and equalization presets.
- Link training, link width/speed, data-link feature state, parity mismatch state, and lane error status.
- Lane margining request/status payloads for lanes 0-15.
- CCIX ESM calibration, enablement, selected data rates, retimer/link-reach details, and per-lane 20GT/25GT equalization.
- Bridge configuration windows, PCI command/status bits, PM/PME state, MSI routing fields, VC resources, AER/DPC error state, ACS policy bits, multicast routing, and L1 substate timing/control.

## Dependencies

The macros depend on the hardware register layout for NBIO 7.2.0 and on adjacent generated headers that provide register addresses or higher-level accessor helpers. This file provides only bit positions and masks; it does not define the register offsets, read/write functions, or semantic enums for encoded fields.

Likely consumers are AMDGPU NBIO/PCIe code paths that combine these constants with register-offset headers and Linux DRM/PCI helpers. Fields with PCIe-standard names correspond to PCI/PCIe config-space capability structures, while `BIFPLR*` prefixes bind them to AMD's generated ASIC register namespace.

## Risks and Notes

- The chunk is mechanically generated and highly repetitive. The main maintenance risk is off-by-one or copied-mask drift in generated definitions, especially in lane-indexed groups and ESM data-rate ladders.
- Some identifiers intentionally look redundant, such as `..._ERR_MASK__..._MASK_MASK`, because the register is itself an error mask register and the suffix denotes the bit mask macro. Renaming or hand-normalizing would break consumers.
- `L`-suffixed constants are used for 16-bit and 32-bit masks, including full-width `0xFFFFFFFFL`. Consumers must use suitably wide unsigned types when shifting or combining them.
- Many fields are encoded multi-bit values, not booleans, even though they share the same `_MASK` pattern. Examples include link width/speed, timeout selections, payload values, bus/window ranges, ESM data rates, L1 timing values, and AER first-error pointers.
- Reserved fields are still exposed as masks. Treating reserved masks as writable policy fields may violate hardware expectations.

## Unresolved Cross-Chunk References

- The first visible lines belong to `BIFPLR3_0_PCIE_ESM_CAP_3`; the initial `ESM_14P0G` through `ESM_14P4G` shift definitions and the register comment are in the previous chunk.
- The complete `BIFPLR3_0_PCIE_ESM_CAP_1` and `CAP_2` sequence is outside this chunk, so the full ESM rate ladder for `BIFPLR3_0` requires prior chunks.
- This chunk starts `BIFPLR4_0` at `// addressBlock: nbio_pcie0_bifplr4_cfgdecp`; the corresponding register-address definitions and any `BIFPLR3_0` address block opening are outside this line range.
- The chunk ends inside `BIFPLR4_0_PCIE_ESM_CAP_1`; later `ESM_10P9G` and mask definitions, plus subsequent `BIFPLR4_0` ESM capability registers, continue in the next chunk.
- No local usage sites are visible here. Any semantics around write-one-to-clear error status bits, read-only capability fields, or hardware sequencing for DPC/ESM/margining must be resolved from driver code and hardware documentation outside this chunk.
