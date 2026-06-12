# Chunk Research: chunk_74db2e500e26_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 2470-4903

## Scope

This chunk is a generated NBIO 7.11 shift/mask header slice. It contains C preprocessor bitfield constants for PCI/PCIe root-complex configuration-space registers under `BIF_CFG_DEV1_RC_*` and `BIF_CFG_DEV2_RC_*` names. The range starts in the middle of the `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL` block, finishes the visible `DEV1_RC` extended capability sequence, switches at line 3387 to address block `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, and then covers `DEV2_RC` from base PCI configuration fields through the start of lane margining.

The range is data-only header content. It has no structs, enums, functions, inline helpers, executable statements, includes, or include-guard boundaries. Within the requested lines there are 2,144 `#define` lines: 1,071 `__SHIFT` constants and 1,073 `_MASK` constants. The imbalance is expected because the chunk starts and ends inside register blocks. There are 288 register/address-block comment markers.

## APIs And Data Defined

- The public API surface is macro pairs named like `BIF_CFG_DEV2_RC_LINK_STATUS__LINK_SPEED__SHIFT` and `BIF_CFG_DEV2_RC_LINK_STATUS__LINK_SPEED_MASK`.
- `__SHIFT` macros provide bit positions for named fields. `_MASK` macros provide already-shifted masks, mostly with the `L` suffix expected by AMDGPU register helper macros.
- These constants are not standalone register addresses. The paired offset header, `nbio_7_11_0_offset.h`, supplies related `regBIF_CFG_DEV1_RC0_*` and `regBIF_CFG_DEV2_RC0_*` offsets. Consumers combine an offset macro with the shift/mask macros here.
- The visible `DEV1_RC` content covers virtual-channel resource status/control, device serial number, advanced error reporting, AER header/TLP-prefix logs, secondary PCIe capability, equalization controls for lanes 0-15, ACS, data link feature, 16GT PHY/link status, 16GT lane equalization, PCIe margining for lanes 0-15, and RTR data.
- The `DEV2_RC` block begins at a new address block and includes base PCI bridge configuration fields: vendor/device ID, command/status, class/revision, BARs, bus numbering, IO/memory/prefetchable limits, capability pointer, ROM, interrupt fields, bridge control, and extended bridge control.
- The `DEV2_RC` PCIe capability content includes power management, PCIe device/link/slot/root capability and control/status fields, `DEVICE_CAP2` / `DEVICE_CNTL2` / `LINK_CAP2` / `LINK_CNTL2` / `LINK_STATUS2`, MSI, SSID, MSI map, vendor-specific extended capability, virtual channels, serial number, AER, secondary PCIe, equalization, ACS, data link feature, 16GT PHY/link fields, and margining lane controls through `LANE_11_MARGINING_LANE_CNTL`.
- Repeated lane groups are intentionally regular. Standard equalization lane controls expose downstream/upstream port receiver presets and preset hints. 16GT lane controls expose `PORT_TX_PRESET` and `PORT_RX_PRESET_HINT`. Margining control/status groups expose receiver number, margin type, usage model, and payload fields.

## Control Flow

There is no runtime control flow in this chunk. The generated macros affect runtime behavior indirectly through compile-time token pasting:

1. A NBIO 7.11 source file includes `nbio_7_11_0_offset.h` and this shift/mask header.
2. Runtime code selects a register offset such as a `regBIF_CFG_DEV*_RC0_*` macro from the offset header.
3. Code reads or writes the register through AMDGPU MMIO/PCIe helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, or `WREG32_PCIE_PORT`.
4. Field extraction or update helpers paste `reg##__##field##__SHIFT` and `reg##__##field##_MASK` to use the macros in this chunk.

The chunk therefore controls bit slicing for PCIe root-complex configuration state. Incorrect definitions could affect link capability/status decoding, bridge command/status handling, MSI programming, virtual-channel setup, AER status/mask/severity handling, ACS policy bits, equalization diagnostics, 16GT status interpretation, and margining command/status handling.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- It describes hardware register state for NBIO 7.11 root-complex configuration blocks for device 1 and device 2.
- Status-style fields include PCI status bits, PCIe device/link/slot/root status bits, VC negotiation status, AER uncorrectable/correctable/root error status, lane error status, 16GT link/parity status, and margining lane status.
- Control-style fields include PCI command bits, bridge control, power-management control/status bits, PCIe device/link/slot/root control, MSI control and data fields, virtual-channel resource control, AER masks/severity/ECRC controls, ACS controls, equalization presets, 16GT controls, and margining lane controls.
- Capability-style fields expose negotiated or static hardware features, including PCIe device/link/slot/root capabilities, VC capabilities, AER capabilities, ACS capabilities, data-link feature capabilities, 16GT link capability, and margining port capability.
- Full-width diagnostic words such as serial-number DWORDs, AER header logs, and TLP-prefix logs use 32-bit masks and zero shifts.

## Dependencies

- Direct include users found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes both the offset and shift/mask headers, and display resource files `dcn35_resource.c` and `dcn351_resource.c`, which include the offset header.
- The paired register offset contract is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`. Its root-complex offsets use `regBIF_CFG_DEV1_RC0_*` and `regBIF_CFG_DEV2_RC0_*` spellings while this header's field names use `BIF_CFG_DEV1_RC_*` and `BIF_CFG_DEV2_RC_*`.
- AMDGPU token-pasting helpers in `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` define `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`, all of which require the exact `reg__field__SHIFT` and `reg__field_MASK` naming convention used here.
- Similar CGS helpers in `sources/linux/drivers/gpu/drm/amd/include/cgs_common.h` define `CGS_REG_FIELD_SHIFT`, `CGS_REG_FIELD_MASK`, `CGS_REG_SET_FIELD`, and `CGS_REG_GET_FIELD`.
- Runtime access depends on AMDGPU register access wrappers and SOC15 addressing macros outside this header. This chunk only supplies the field layout, not access type, reset value, write-one-to-clear behavior, or side-effect semantics.
- Adjacent generated NBIO 7.11 header chunks define the missing beginning/end of the cut register blocks and the rest of the file's address blocks.

## Risks And Invariants

- Exact generated-register-map fidelity is the key invariant. A wrong shift or mask compiles cleanly but extracts, clears, or sets the wrong hardware bits.
- Each field normally requires a consistent pair: `REG__FIELD__SHIFT` must agree with `REG__FIELD_MASK`. This chunk has unmatched-looking counts only because it starts and ends inside register definitions.
- Token spelling is part of the API. Changing underscores, `DEV1`/`DEV2` prefixes, `RC` naming, field names, or suffixes can break token-pasting consumers or make them target a different register family.
- `DEV1_RC` and `DEV2_RC` layouts are highly repetitive but not interchangeable. Copying a field between device blocks or from another NBIO version can silently encode a different root-complex capability.
- AER status, mask, and severity registers intentionally reuse nearly identical field names with different semantic suffixes. Confusing `*_STATUS`, `*_MASK`, and `*_SEVERITY` fields can invert reporting or severity behavior.
- Status fields in this header do not encode write semantics. Some hardware status bits may be write-one-to-clear or hardware-owned; the presence of a mask does not make ordinary read/modify/write safe.
- Multiword logs and serial numbers have 32-bit masks. Users must handle ordering and capture rules elsewhere; this header does not describe when the hardware snapshots log words.
- The line-range boundaries are not standalone. The first visible lines are only masks for `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL`, whose shifts begin before this chunk, and the final visible lines are only part of `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL`.

## Unresolved Cross-Chunk References

- The start of `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL` is before line 2470. This report only sees its trailing mask macros and the following status block.
- The earlier portion of `DEV1_RC` base PCI and PCIe capability definitions is outside this range, so this chunk cannot fully describe device 1 root-complex configuration.
- `DEV2_RC_LANE_11_MARGINING_LANE_CNTL` continues after line 4903, followed by its status block and later lane margining definitions. This chunk only captures the beginning of that register.
- The matching numeric offsets, base indices, and address-space selection live in `nbio_7_11_0_offset.h`; this chunk has only field-level masks and shifts.
- Hardware access properties, reset values, reserved-bit requirements, and side effects are not visible in this generated mask header.
- Actual runtime call sites for most specific root-complex fields are outside the requested range; consumers may use generic AMDGPU field helpers without references visible in this chunk.
