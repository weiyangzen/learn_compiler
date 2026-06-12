# Chunk Research: chunk_a7468b4375e3_0056

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 132857-135293

## Scope

This chunk is a generated bitfield-shift/mask slice from the AMD NBIO 7.7.0 register header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries.

The range begins at the final mask macro for `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL`, continues through the `BIFPLR5_1` PCIe/CCIX and 32 GT/s fields, then covers most of the root-complex config-space fields for `BIF_CFG_DEV0_RC1` and the beginning of the parallel `BIF_CFG_DEV1_RC1` block. It ends inside `BIF_CFG_DEV1_RC1_DEVICE_CNTL2`, before that register's remaining mask macros.

Within the requested lines there are 2,153 `#define` entries: 1,079 `__SHIFT` constants and 1,074 `_MASK` constants. The small imbalance is caused by the chunk starting and ending mid-register group. The chunk also includes 278 register comment headers and two visible generated address-block comments: `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`.

## APIs And Data Defined

The API surface is the macro namespace exported by this generated header. Consumers use the macros with register access helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, and related SOC15 MMIO helpers.

The bitfield macro convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask at its in-register position.
- Single-bit fields use one-bit masks; multi-bit fields use contiguous masks aligned to the matching shift.

Major visible macro families include:

- `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL` and `BIFPLR5_1_LANE_15_MARGINING_LANE_STATUS` for receiver number, margin type, usage model, and payload/status fields.
- `BIFPLR5_1_PCIE_CCIX_*` for CCIX capability-list, vendor/header, ESM capability, required/optional ESM support, ESM status, and ESM control fields.
- `BIFPLR5_1_ESM_LANE_<0-15>_EQUALIZATION_CNTL_20GT` and `_25GT`, where each lane has downstream/upstream transmit-preset fields using low and high nibbles.
- `BIFPLR5_1_PCIE_CCIX_TRANS_*` and `BIFPLR5_1_LINK_*_32GT` for 32 GT/s link capability, control, and status fields such as equalization request/complete, modified TS behavior, FLIT mode support, and transmitter precoding.
- `BIF_CFG_DEV0_RC1_*` for device 0 root-complex config-space fields: vendor/device IDs, command/status, revision/class/header/BIST, BARs, bus ranges, bridge windows, interrupt/bridge controls, PM capability, PCIe capability, device/link/slot/root capabilities and controls, MSI, subsystem ID, MSI mapping, vendor-specific capability, virtual channels, device serial number, AER, secondary PCIe capability, lane equalization, ACS, data-link feature, 16 GT/s PHY capability, and lane margining for lanes 0-15.
- `BIF_CFG_DEV1_RC1_*` begins the same root-complex config-space shape for device 1 and reaches the first mask subset of `DEVICE_CNTL2`.

The `BIF_CFG_DEV0_RC1` and `BIF_CFG_DEV1_RC1` sections are strongly patterned. Many registers mirror standard PCI/PCIe config-space fields: command bits, status flags, bridge memory/prefetchable windows, link capabilities/status, slot hotplug controls/status, root PME status, completion timeout controls, ARI/atomic/LTR/OBFF fields, MSI control/data, AER status/mask/severity, ACS capability/control, and lane equalization/margining registers.

## Control Flow

There is no local runtime control flow. The file is included into NBIO C code, and the macros participate in compile-time construction of register field operations.

The typical downstream flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio_7_7_0_offset.h` and this `nbio_7_7_0_sh_mask.h`.
2. Code reads a NBIO register through SOC15 helpers such as `RREG32_SOC15`, `RREG32_PCIE_PORT`, or an offset computed from `SOC15_REG_OFFSET`.
3. Helper macros paste or reference the register and field names to apply `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
4. The resulting value is used to test status bits, extract field values, or update a field before writing the register back.

This chunk therefore affects control flow indirectly. If a field mask or shift is wrong, callers may take the wrong branch after a status read or program the wrong hardware field during PCIe/NBIO setup.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit positions for hardware and PCIe configuration state owned by the NBIO block.

Visible state described by these macros includes:

- CCIX ESM support, current data rate, calibration-complete state, calibration trigger, enable, timeout selections, link reach target, retimer presence, and compliance mode.
- Per-lane ESM transmit preset state for 20 GT/s and 25 GT/s operation.
- PCIe 32 GT/s capability, control, and status state, including supported link speeds, FLIT support, equalization state, modified training sequence behavior, and transmitter precoding request/status.
- Root-complex config state for device 0 and device 1: PCI command/status bits, class/revision/header information, bridge bus/window registers, PM control/status, PCIe device/link/slot/root capabilities, MSI programming, virtual-channel resource controls, AER error status/masking/severity, secondary capability controls, lane equalization, ACS controls, data-link feature controls/status, 16 GT/s PHY/lane controls, and lane margining controls/status.

Most `*_STATUS` and `*_CAP` fields are read-oriented from a software perspective, while `*_CNTL`, `*_COMMAND`, mask, severity, MSI, bridge-window, and capability-control fields are commonly used for read-modify-write programming. The header does not encode access permissions; consumers must know which hardware fields are writeable, sticky, write-one-to-clear, or read-only.

## Dependencies

- Direct in-tree consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header along with the matching offset header.
- Matching register-offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk supplies field shifts/masks but not register addresses.
- Register access and field manipulation depend on AMDGPU/SOC15 helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- The macro names must match the register names used by `nbio_v7_7.c` and any generated register tables. The field helpers rely on exact token spelling, including the register prefix, field name, and `__SHIFT`/`_MASK` suffix forms.
- Hardware semantics come from the NBIO 7.7.0 register database and PCIe/CCIX specifications. This header records positions, not meaning beyond symbolic field names.

## Risks And Invariants

- The main invariant is generated bitfield fidelity. Any manual change to a numeric mask or shift can silently corrupt PCIe/NBIO register programming.
- Shift and mask definitions must stay paired. This requested range starts at a lone `LANE_15_MARGIN_PAYLOAD_MASK` whose matching shifts and other masks are in the previous chunk, and it ends before several `BIF_CFG_DEV1_RC1_DEVICE_CNTL2` masks.
- Multi-bit masks must remain aligned with their shifts. Examples include CCIX cap-list pointers, link-speed vectors, bridge-window bases/limits, slot power/physical slot fields, MSI vector fields, VC arbitration tables, AER status sets, and PCIe link/lane equalization nibbles.
- Repeated lane and device blocks are copy-pattern heavy. A lane number, device number, or speed suffix typo can compile while targeting a different field than intended.
- `BIF_CFG_DEV0_RC1` and `BIF_CFG_DEV1_RC1` share many field layouts, but they are separate macro namespaces. Consumers should not assume one device's macros can be substituted for the other without checking the matching offset/register name.
- Several config-space fields may have special write behavior outside the header, especially status, interrupt, AER, hotplug, and margining fields. A mask that identifies a bit is not proof that normal read-modify-write is safe for that bit.
- This header is generated and very large. Formatting-only regeneration can still affect consumers if macro spelling, suffix conventions, or line continuations change.

## Unresolved Cross-Chunk References

- Lines before 132857 contain the rest of `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL`, including its shift macros and earlier masks.
- Lines after 135293 contain the remaining `BIF_CFG_DEV1_RC1_DEVICE_CNTL2` masks, followed by later `BIF_CFG_DEV1_RC1` PCIe capability, MSI, AER, ACS, equalization, and margining definitions.
- The offset header is required to map these bitfields to actual register addresses; this chunk alone cannot identify MMIO offsets.
- The executable call sites in `nbio_v7_7.c` and related AMDGPU helpers determine which fields are actually read or written on this ASIC.
- The authoritative generator/source database for NBIO 7.7.0 is not present in this chunk, so field intent, reset values, write semantics, and PCIe/CCIX compliance details remain external.
