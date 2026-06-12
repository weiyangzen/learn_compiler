# Chunk Research: chunk_3631048a2e0a_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 46371-48843

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It contains C preprocessor constants only. Each visible `#define` exposes either a register-field bit offset through a `__SHIFT` macro or a field bit coverage through a `_MASK` macro. There are no functions, structs, enums, storage declarations, inline helpers, or executable statements in this range.

The slice starts immediately after the `//DEV1_PF0_D3HOTD0_RST_CTRL` register comment from the previous line and includes the field definitions for that register. It then covers device/function reset and D-state fields for DEV1/DEV2, BIF port D-state fields, BIF RAS controls/status, SION decoder credit/throttle controls, and a large part of the PCIe configuration-space field map for `BIF_CFG_DEV0_EPF0_0`. The range ends inside `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS`, after only the first status-field shift macro for that register.

## APIs And Data Defined

- Defines 2,119 visible register-field macros: 1,060 `__SHIFT` macros and 1,059 `_MASK` macros. The shift/mask imbalance is caused by chunk boundary cuts through logical register groups.
- Uses the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, with register grouping comments such as `//DEV2_PF0_FLR_RST_CTRL` and address-block comments such as `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`.
- Defines DEV1/DEV2 reset and power-state fields:
  - `DEV1_PF0_D3HOTD0_RST_CTRL` and `DEV1_PF1_D3HOTD0_RST_CTRL` low-bit PF config/privilege reset controls.
  - `DEV2_PF0_FLR_RST_CTRL` through `DEV2_PF6_FLR_RST_CTRL` FLR reset controls, including PF config bits, FLR grace mode/timeout, and dummy response status fields.
  - `BIF_DEV2_PF0_DSTATE_VALUE` through `BIF_DEV2_PF6_DSTATE_VALUE` target, reset-needed, and ack D-state values.
  - `DEV2_PF0_D3HOTD0_RST_CTRL` through `DEV2_PF6_D3HOTD0_RST_CTRL`.
  - `BIF_PORT0_DSTATE_VALUE`, `BIF_PORT1_DSTATE_VALUE`, and `BIF_PORT2_DSTATE_VALUE`.
- Defines the `nbio_nbif0_bif_ras_bif_ras_regblk` group:
  - `BIFL_RAS_CENTRAL_CNTL` and `BIFL_RAS_CENTRAL_STATUS`.
  - `BIFL_RAS_LEAF0_CTRL` through `BIFL_RAS_LEAF2_CTRL`.
  - `BIFL_RAS_LEAF0_STATUS` through `BIFL_RAS_LEAF2_STATUS`.
  - `BIFL_IOHUB_RAS_IH_CNTL` and `BIFL_RAS_VWR_FROM_IOHUB`.
- Defines the `nbio_nbif0_nbif_sion_SIONDEC` group for SION credit and slot allocation:
  - Repeated CL0, CL1, and CL2 `RdRsp`, `WrRsp`, and `Req` burst target/time slot registers.
  - Repeated request, data, read-response, and write-response pool credit allocation registers.
  - `SION_CNTL_REG0` and `SION_CNTL_REG1` control fields.
- Defines much of `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, mapping PCI/PCIe config-space fields for endpoint function `BIF_CFG_DEV0_EPF0_0`:
  - Standard config header fields: vendor/device IDs, command/status, revision/class codes, cache line, latency, header, BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, adapter IDs, and vendor capability list fields.
  - Power management capability and status/control fields.
  - PCIe capability, device/link capability/control/status fields, including PCIe capability 2, link control/status 2, MSI, MSI-X, vendor-specific enhanced capability, virtual channel resources, device serial number, advanced error reporting, BAR enhanced capability, power budgeting, DPA, secondary PCIe extended capability, lane equalization, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, data link feature, 16GT PHY fields, and margining fields.
  - Per-lane equalization fields for lanes 0-15 and 16GT equalization fields for lanes 0-15.
  - Margining control/status fields for lanes 0-11, a complete lane 12 margining control group, and the first shift macro for lane 12 margining status.

## Control Flow

There is no direct control flow in this chunk. The constants become part of the compile-time register-field API for AMDGPU NBIO 7.7.0 code.

The implied runtime flow is external to this header:

1. AMDGPU NBIO/BIF code includes this generated shift/mask header together with matching register offset headers.
2. Register helper macros combine an MMIO or configuration register address with these shift and mask constants.
3. Reset, power management, RAS, SION, PCIe capability, virtualization, AER, and lane/link-management code composes field values by shifting them by the `__SHIFT` macro and masking them with the paired `_MASK`.
4. Status paths decode hardware state by applying the same masks and shifts to values read from NBIO/BIF registers or PCIe config-space images.

## State And Data Effects

- This chunk declares no software state and performs no mutation by itself.
- The constants indirectly describe hardware-visible state when used by consumers. Wrong constants can affect NBIO reset handling, PCIe configuration reporting, RAS signaling, SR-IOV exposure, error-reporting bits, lane equalization, and PCIe margining behavior.
- DEV/PF reset groups describe bit positions for PF reset enable/sticky/privilege controls, FLR grace behavior, FLR timeout, and host/DMA dummy response status.
- D-state groups expose target, acknowledge, and D3hot-to-D0 reset-required fields for per-PF and per-port power transitions.
- RAS groups expose central and leaf interrupt/message selection, interrupt enablement, message ID, hardware assertion, and status-valid/result flags.
- SION groups expose credit/slot allocator state for request, read-response, write-response, and data paths across client lanes CL0-CL2.
- PCIe config groups expose both writable controls and read/report fields. Examples include command bits, device/link control knobs, error masks/severity/status fields, MSI/MSI-X table metadata, SR-IOV VF counts and BARs, ACS/ATS/PASID controls, and per-lane equalization/margining request/status payloads.
- Many masks use 16-bit or 32-bit packed fields. Several groups pack unrelated subfields into one register, so callers must preserve neighboring bits when writing through read-modify-write helpers.

## Dependencies

- Depends on the companion NBIO 7.7.0 register offset/address definitions, especially the matching generated offset headers for `nbio_7_7_0`. This file gives field positions only, not register addresses.
- Depends on AMDGPU register helper macros that expect the exact generated macro names. Renaming or reshaping a macro can break token-pasting register access code even when the numeric value is unchanged.
- Depends on the hardware register database that generated these values. The chunk does not define reset values, legal enum meanings, access permissions, write-one-to-clear behavior, timing requirements, or programming sequences.
- Depends on PCI/PCIe architectural interpretation for many `BIF_CFG_DEV0_EPF0_0_*` fields. The header names mirror config-space concepts but do not explain their semantic values.
- Depends on adjacent generated chunks for complete logical groups at both boundaries: the opening `DEV1_PF0_D3HOTD0_RST_CTRL` comment is outside this range, and the ending lane 12 margining status group continues after this range.

## Risks And Invariants

- Manual edits are high risk because these constants are hardware ABI data. A typo can compile cleanly while programming or decoding the wrong hardware bits.
- Complete fields should normally have both a `__SHIFT` macro and a `_MASK` macro. This range has boundary exceptions because it starts after a register comment and ends after the first shift of `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS`.
- Repeated DEV2 PF groups must remain structurally synchronized unless the hardware specification intentionally diverges them. `PF0` through `PF6` FLR, D-state, and D3hot-to-D0 groups use repeated layouts.
- SION CL0/CL1/CL2 credit and timeslot groups are repeated allocator tables. Mixing a client-lane index or response/request path can create traffic throttling or credit accounting errors.
- RAS status/control fields are operationally sensitive. Incorrect masks can route or suppress error interrupts, misdecode fatal/nonfatal/correctable results, or report invalid leaf status.
- PCIe config fields are externally visible to the OS, firmware, hypervisors, and devices. Incorrect capability, SR-IOV, AER, ACS, ATS, PASID, MSI, or MSI-X masks can cause enumeration, virtualization, isolation, or error-handling failures.
- Lane equalization and margining fields are width-sensitive and highly repeated. Wrong per-lane macro names or masks can target the wrong lane, corrupt training/margining control payloads, or misread lane status.
- The `L` suffixes make constants C long literals. Consumers should avoid signedness and width assumptions when composing masks that use upper bits such as `0x80000000L` or multi-bit high-byte fields.

## Unresolved Cross-Chunk References

- Line 46370 contains the `//DEV1_PF0_D3HOTD0_RST_CTRL` register comment immediately before this range. This chunk includes the group body but not its visible group header.
- Earlier chunks contain the preceding DEV1 FLR reset and DEV1 D-state definitions needed to reconstruct the full DEV1 reset/power-control area around this slice.
- Lines after 48843 contain the rest of `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS`, including the remaining shift macros and the paired masks for lane 12 margining status.
- Later chunks likely continue lane margining status/control groups for lanes beyond 12, so this chunk alone cannot prove the full margining capability surface or all lane repetitions.
- Companion offset headers and any generated address macros are outside the requested range, so this report cannot map the visible field definitions to exact MMIO or config-space addresses.
- Driver call sites that apply these macros are outside this chunk. Exact sequencing for FLR, D3hot-to-D0 reset, RAS interrupt handling, SION credit programming, PCIe capability exposure, SR-IOV setup, AER handling, lane equalization, and margining remains cross-file context.
- Legal values for fields such as D-state target/ack values, FLR grace timeout encodings, RAS message IDs/results, SION allocation quantities, PCIe link speeds/widths, device/link control encodings, SR-IOV controls, and margining request/status payloads are not defined in this chunk and must be resolved from PCIe specifications, AMD hardware documentation, or higher-level driver code.
