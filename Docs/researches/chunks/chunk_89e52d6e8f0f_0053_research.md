# Chunk Research: chunk_89e52d6e8f0f_0053

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 126355-128802

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header section. It exports C preprocessor macros only: no functions, structs, inline helpers, storage, or executable control flow are defined here. The visible macros describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for BIF PCIe/link/margining/configuration registers.

The chunk begins in the tail of `BIFPLR6_1_LANE_1_MARGINING_LANE_STATUS` mask definitions and ends inside `BIF_CFG_DEV1_RC1_LINK_CNTL` shift definitions, so both boundaries depend on adjacent chunks for full register-group coverage.

## APIs And Register Macro Surface

- `BIFPLR6_1_LANE_1_MARGINING_LANE_STATUS` tail masks: receiver number, margin type, usage model, and margin payload status masks.
- `BIFPLR6_1_LANE_2_MARGINING_LANE_CNTL` through `BIFPLR6_1_LANE_15_MARGINING_LANE_STATUS`: per-lane margining control/status fields. Each control/status pair uses a common layout for receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload at bits 8-15.
- `BIFPLR6_1_PCIE_CCIX_*`: CCIX enhanced capability list/header/capability macros, ESM required/optional capability, ESM status, and ESM control. These expose data-rate support bits for 2.5GT, 5GT, 8GT, 16GT, 20GT, and 25GT; calibration and enable bits; timeout fields; reach/retimer fields; and capability list next-pointer fields.
- `BIFPLR6_1_ESM_LANE_[0-15]_EQUALIZATION_CNTL_20GT` and `_25GT`: per-lane ESM equalization preset macros for downstream/upstream 20GT and 25GT transmit presets. Each lane has DSP and USP preset shifts at 0 and 4 with low/high-nibble masks.
- `BIFPLR6_1_PCIE_CCIX_TRANS_CAP` and `BIFPLR6_1_PCIE_CCIX_TRANS_CNTL`: CCIX transaction-layer support and control macros for optimized TLP processing, extended formats, request capabilities, PASID/atomic op support, and ESM traffic transition control.
- `BIF_CFG_DEV0_RC1_*`: a large root-complex PCI/PCIe configuration-space macro block for address block `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`. Visible registers cover vendor/device IDs, PCI command/status/class/header/BIST/BARs, bridge bus and memory windows, interrupt/bridge controls, power management, PCIe capability, device/link/slot/root capabilities and controls, MSI/SSID/MSI map, vendor-specific and virtual-channel extended capabilities, serial number, AER status/masks/severity/log/root error reporting, secondary PCIe capability, lane equalization, ACS, DLF, 16GT PHY/link/equalization/parity, and margining capability/lane controls.
- `BIF_CFG_DEV1_RC1_*`: the beginning of the analogous root-complex configuration block for address block `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`. The visible portion covers vendor/device IDs through the early `LINK_CNTL` shift fields.

All exported symbols follow the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field lsb.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask.

Consumers are expected to combine these with register offsets from companion `*_d.h` headers or generated accessor helpers elsewhere in the AMDGPU code.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is declarative ordering:

1. Complete the remaining BIFPLR6_1 margining lane status/control macro sequence.
2. Define BIFPLR6_1 CCIX, ESM, and transaction capability fields.
3. Start a new address block for `BIF_CFG_DEV0_RC1`.
4. Enumerate DEV0 RC1 legacy PCI config, PCIe base capability, extended capability, AER, lane/equalization, 16GT, and margining fields.
5. Start the next address block for `BIF_CFG_DEV1_RC1`.
6. Enumerate DEV1 RC1 fields until the chunk boundary cuts off `BIF_CFG_DEV1_RC1_LINK_CNTL`.

Compilation effects are limited to macro availability after preprocessing.

## State And Data Model

The state represented here is hardware register state, not software-owned memory. The macros model:

- PCI/PCIe configuration identity and bridge state: vendor/device IDs, command/status, class codes, header/BIST, BARs, bus numbers, I/O and memory aperture windows, interrupt line/pin, and bridge control.
- PCI power-management state: PME support/control, power state, data select/scale, PME status, and bus power enable.
- PCIe device/link/slot/root state: payload/read request sizes, error enable/status bits, link speed/width, ASPM and clock power management, retraining, data link active, bandwidth notifications, hot-plug/slot status, root error reporting, and completion timeout controls.
- AER state: uncorrectable/correctable error status, masks, severity, header logs, TLP prefix logs, root error command/status, and error source IDs.
- Link training/equalization state: 8GT lane presets, 16GT equalization completion/phase status, parity mismatch status, and lane-specific 16GT presets.
- Margining state: port readiness, software margining ownership, per-lane receiver/margin type/usage/payload control, and matching per-lane status.
- CCIX/ESM state: CCIX capability descriptors, ESM data-rate support/status/control, calibration, timeout, reach, retimer, and per-lane 20GT/25GT presets.

Repeated lane groups use identical layouts with only the lane number and register prefix changing. This repetition is intentional and reflects hardware register replication.

## Dependencies

- The chunk depends on C preprocessor semantics and integer constant expressions. The constants use `L`-suffixed hexadecimal literals, so consumers should treat them as long integer constants.
- Companion register-address headers are required to map these masks to actual MMIO/config offsets. This chunk supplies only shifts/masks, not register addresses.
- AMDGPU/NBIO code elsewhere is expected to use standard bitfield operations such as masking, shifting, and read-modify-write around these definitions.
- Generated naming must remain synchronized with other NBIO 7.2.0 headers and any scripts that produce or validate AMD register macro names.

## Risks

- Because this file is generated-style hardware description, manual edits risk silently desynchronizing driver bit operations from hardware documentation.
- Boundary truncation in this chunk is real: line 126355 starts after the first lane-1 status shifts and line 128802 ends before all `BIF_CFG_DEV1_RC1_LINK_CNTL` masks and later DEV1 blocks. Any merged report must reconcile these groups with neighboring chunks.
- Repeated lane blocks are highly regular. Copy/paste or generation errors in a single lane's number, shift, or mask would compile cleanly but target the wrong bitfield at runtime.
- `0xFFFFFFFFL` masks and high-bit masks such as `0xFF000000L`, `0xFFF00000L`, and `0x80000000L` can interact poorly with signed `long` assumptions on unusual compilation targets, although Linux driver code normally uses fixed-width unsigned register values around these macros.
- Status/error fields may be write-one-to-clear or have side effects in the actual hardware register semantics; this header does not encode access type, reset value, or side-effect metadata.

## Unresolved Cross-Chunk References

- The full definition of `BIFPLR6_1_LANE_1_MARGINING_LANE_STATUS` begins before this chunk, so its `__SHIFT` macros and possibly earlier masks must be read from the previous chunk.
- The `BIFPLR6_1` register family likely starts well before this chunk and may include the address offsets and related lane-0/lane-1 margining fields outside this range.
- The `BIF_CFG_DEV1_RC1_LINK_CNTL` group is incomplete at the end of this chunk; masks and following DEV1 RC1 link/status/slot/root/AER/equalization/margining definitions should continue in the next chunk.
- This chunk references address blocks by comment only. The associated address definitions and any generated register index tables are outside the visible range.
- Access semantics, reset values, hardware generation provenance, and consuming driver call sites are not visible in this header chunk.
