# Chunk Research: chunk_481abed8e9ca_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 70950-73398

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice. It contains C preprocessor field definitions for PCIe configuration-space registers and enhanced capability registers. The range is data-only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are present in this slice.

The chunk starts in the tail of the `BIF_CFG_DEV2_EPF2_0` endpoint-function register map with DPA, ACS, PASID, ARI, TPH requester, and TPH steering-tag table fields. It then has empty address-block markers for `nbio_nbif0_pciemsix_0_mp2_MSIXTDEC` and `nbio_nbif0_pciemsix_0_mp2_MSIXPDEC`, followed by the `nbio_pcie0_bifplr0_cfgdecp` bridge/root-port configuration decode block. Most of the range is `BIFPLR0_0_*` PCI/PCIe root-port capability, status, control, error-reporting, multicast, low-power, DPC, ESM, DLF, and 16 GT/s PHY field definitions.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Within the requested range there are 2,155 visible `#define` directives: 1,078 shift macros and 1,077 mask macros. The one-count mismatch is caused by the chunk ending at line 73398 before `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT__LANE_7_USP_16GT_TX_PRESET_MASK` on line 73399.
- Shift macros provide the bit position for a field. Mask macros provide the literal bit mask, usually with an `L` suffix and widths ranging from byte/word fields to full `0xFFFFFFFFL` capture/log registers.
- The macros are paired with register-offset definitions from `nbio_7_2_0_offset.h`, for example `regBIF_CFG_DEV2_EPF2_0_*` offsets around the same endpoint-function map and `cfgBIFPLR0_0_*`/root-port config offsets in related generated NBIO offset headers.

Major visible register families include:

- `BIF_CFG_DEV2_EPF2_0_PCIE_DPA_*`: dynamic power allocation status/control plus eight substate power allocation bytes.
- `BIF_CFG_DEV2_EPF2_0_PCIE_ACS_*`, `PASID_*`, `ARI_*`, and `TPH_REQR_*`: enhanced capability headers, capability bits, enable/control bits, and TPH steering tag tables 0-63.
- `BIFPLR0_0_VENDOR_ID` through classic bridge/header fields: vendor/device IDs, command/status, revision/class, cache/latency/header/BIST, bus numbering, I/O and memory base/limit windows, ROM, interrupt line/pin, and bridge control.
- `BIFPLR0_0_PMI_*`, `PCIE_CAP*`, `DEVICE_*`, `LINK_*`, `SLOT_*`, and `ROOT_*`: standard PCI PM and PCIe capability fields for power state, error enables, payload/read request sizing, link speed/width/status, slot hotplug, root error/PME state, and PCIe capability version/type metadata.
- `BIFPLR0_0_MSI_*`, `SSID_*`, and `MSI_MAP_*`: MSI capability/message address/data fields, subsystem ID fields, and MSI mapping capability flags.
- Vendor-specific and virtual-channel capability blocks: VSEC headers/scratch registers and VC port/resource capability, control, status, TC-to-VC maps, and VC negotiation state.
- Device serial number and Advanced Error Reporting: DSN dwords, uncorrectable/correctable status, masks, severity, ECRC/multiple-header controls, header logs, root error command/status, source IDs, and TLP prefix logs.
- Secondary PCIe and equalization controls: link control 3, lane error status, and lane 0-15 equalization preset/hint fields for the non-16GT secondary capability.
- ACS and multicast on `BIFPLR0_0`: source validation, translation blocking, peer-to-peer redirect/egress control, multicast group/window/address/receive/block/overlay BAR fields.
- L1 PM substates and DPC/RP PIO: L1.1/L1.2 capability/control timing fields, DPC trigger/control/status/source ID, and RP PIO status/mask/severity/system-error/exception plus TLP header/prefix logs.
- ESM, DLF, and 16GT PHY capability blocks: ESM status/control and speed buckets from 8.0 GT/s through 28.0 GT/s, data-link feature exchange/status, 16GT link equalization status, parity mismatch status, and the beginning of per-lane 16GT TX preset controls.

## Control Flow

There is no runtime control flow in this chunk. These definitions affect behavior only through macro expansion in code that reads, writes, or updates NBIO/PCIe registers.

Typical consuming flow:

1. NBIO or display code includes `nbio_7_2_0_offset.h` and `nbio_7_2_0_sh_mask.h`.
2. Code obtains a register offset through generated `reg*` or `cfg*` constants and reads/writes it through AMDGPU helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, or `WREG32_PCIE_PORT`.
3. Field values are extracted or inserted with helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD`, which depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names.

Incorrect values in this chunk can redirect later control decisions indirectly. For example, wrong PCIe link status masks can misreport negotiated speed/width or training state; wrong AER/DPC masks can hide or misclassify errors; wrong L1 PM or DLF fields can program unsupported low-power/link-feature behavior.

## State And Data Effects

- The chunk itself has no mutable program state and performs no I/O.
- Consumers use these constants to manipulate hardware state in PCIe/NBIO configuration space.
- Hardware state represented here includes endpoint and root-port capability advertisement, command/status enable bits, bridge window decoding, MSI configuration, PCIe link training/status, ACS/PASID/ARI/TPH features, VC mapping, AER/DPC error handling, multicast routing, L1 PM substates, data-link feature exchange, ESM speed capability reporting, and 16GT equalization/parity state.
- Many status registers are likely read/clear or write-one-to-clear at runtime according to PCIe semantics, but this header does not encode access type. Consumers must know the register semantics from hardware documentation or higher-level driver code.
- The repeated table/pattern families are stateful at the hardware level: TPH tables encode steering tags, lane equalization controls encode per-lane presets, ESM capability bits advertise supported speeds, and RP PIO/AER logs capture failing TLP context.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes both `nbio/nbio_7_2_0_offset.h` and this shift/mask header. It uses the generated masks through register helper macros for NBIO setup, strap revision extraction, memory-controller access enablement, doorbell ranges, interrupt control, and related NBIO programming.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` include `nbio_7_2_0_offset.h`; any field-level manipulation of these NBIO registers also requires matching shift/mask definitions from this file or equivalent local constants.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, which supplies register addresses/base indexes. This chunk supplies only bit layout within those registers.
- Register access depends on AMDGPU register helper infrastructure such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- Semantic interpretation depends on the PCI/PCIe specifications and AMD's generated register database. This chunk records bit positions and masks, not reset values, access permissions, side effects, or legal field encodings.

## Risks And Invariants

- Numeric fidelity is the central invariant. A single wrong shift or mask can compile cleanly while setting, clearing, or reading the wrong hardware bit.
- Macro names are part of the API. Token-pasting and helper macros depend on exact register and field names, including prefixes such as `BIF_CFG_DEV2_EPF2_0_` and `BIFPLR0_0_`.
- Shift/mask pairs must match. For example, a mask like `0xF8000000L` must correspond to a shift of `0x1b`; validators should compare both width and position.
- Repeated families should remain structurally regular: TPH tables 0-63 use lower/upper 8-bit entries, equalization lane blocks repeat per lane, RP PIO status/mask/severity/system-error/exception share CFG/IO/MEM bit positions, and ESM capability dwords map contiguous speed buckets.
- Some generated names are awkward but intentional API contracts, such as fields containing repeated words (`*_MASK_MASK`) or typo-like names (`SUPPORED`). Renaming them for style would break consumers.
- Empty address-block markers for MSI-X decode sections indicate generated block boundaries with no visible field macros in this slice; they should not be treated as missing code.
- Access-type assumptions are not visible here. Error status, DPC, PME, slot status, and link status fields may have hardware-specific clear/update rules that cannot be inferred safely from masks alone.
- This chunk is not a standalone complete header. It begins and ends inside the generated file, so local pair-count checks need to account for cross-chunk continuation.

## Unresolved Cross-Chunk References

- Lines before 70950 contain the beginning of the `BIF_CFG_DEV2_EPF2_0` endpoint-function map. This chunk starts at `PCIE_DPA_STATUS`, so earlier base PCI configuration, PM, MSI, PCIe link/device, and related endpoint fields are outside scope.
- Line 73399 contains `BIFPLR0_0_LANE_7_EQUALIZATION_CNTL_16GT__LANE_7_USP_16GT_TX_PRESET_MASK`, the missing partner for the lane 7 USP shift visible at line 73397. Later lines continue 16GT lane equalization controls for lanes 8 and above.
- The corresponding offsets for all visible registers are outside this chunk in `nbio_7_2_0_offset.h`; absolute register addresses and base indexes cannot be resolved from this shift/mask slice alone.
- Runtime users and policy decisions are outside the chunk. The header does not show which fields are actually used by `nbio_v7_2.c`, DCN resource code, PCIe link management, AER/DPC handling, or firmware/BIOS setup paths.
- Reset values, legal encodings, access permissions, and side effects require the generated hardware register database or PCIe/AMD documentation, not just this header.
