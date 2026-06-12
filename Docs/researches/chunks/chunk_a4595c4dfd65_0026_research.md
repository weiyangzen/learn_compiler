# Chunk Research: chunk_a4595c4dfd65_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 61899-64332

## Scope and Purpose

This chunk is part of the generated AMD NBIO 4.3.0 register field shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space fields in two adjacent register namespaces:

- `PSWUSCFG0_1_*`, continuing from the previous chunk at `DEVICE_CAP2` masks and then covering device/link, MSI, SSID, vendor-specific, VC, AER, secondary PCIe, ACS, multicast, LTR, ARI, DLF, 16 GT/s PHY, margining, and 32 GT/s PHY capability fields through lane 15.
- `BIF_CFG_DEV0_RC1_*`, beginning a new address block named `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` at line 63206 and covering root-complex PCI configuration header, power management, PCIe capability, slot/link/device controls, MSI, SSID, vendor-specific, VC, AER, secondary PCIe, lane equalization, and ACS fields before stopping inside `PCIE_DLF_ENH_CAP_LIST`.

The chunk defines 2,151 field macros: 1,069 `__SHIFT` constants and 1,082 `_MASK` constants. No functions, structs, enums, or executable statements are present.

## API Surface

The public API exposed by this chunk is entirely macro-based. Each register field is represented by a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset of the field within the register value.
- `<REGISTER>__<FIELD>_MASK`, the bit mask to isolate or update that field.

Consumers normally combine these with the companion offset constants in `nbio_4_3_0_offset.h`, such as `cfgPSWUSCFG0_1_DEVICE_CNTL2`, `cfgPSWUSCFG0_1_PCIE_UNCORR_ERR_STATUS`, `cfgBIF_CFG_DEV0_RC1_VENDOR_ID`, and `cfgBIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST`. The header does not define access helpers itself; it supplies the field metadata that register read/modify/write helpers in the AMDGPU/NBIO driver stack can use.

Major visible API groups include:

- PCIe device/link capability and control fields: `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, plus `LINK_CAP_16GT`, `LINK_STATUS_16GT`, `LINK_CAP_32GT`, `LINK_CNTL_32GT`, and `LINK_STATUS_32GT`.
- Interrupt and identity fields: MSI capability/message address/data fields, subsystem ID fields, vendor/device IDs, class/revision fields, interrupt line/pin fields, and device serial number fields.
- PCIe extended capability list headers: vendor-specific, VC, AER, secondary PCIe, ACS, multicast, LTR, ARI, DLF, PHY 16 GT/s, PHY 32 GT/s, and margining capability list registers.
- PCIe error reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER control flags, header logs, TLP prefix logs, and lane error status.
- Per-lane tuning/status fields: 8 GT/s equalization controls for lanes 0-15, 16 GT/s equalization controls for lanes 0-15, 32 GT/s equalization controls for lanes 0-15, and PCIe margining lane control/status for lanes 0-15.
- Root-complex bridge configuration fields in `BIF_CFG_DEV0_RC1_*`: command/status, BARs, bus-number and latency windows, I/O and memory aperture windows, ROM base, power management, PCIe device/link/slot controls, MSI, VC, AER, ACS, and related capability headers.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, which mirrors hardware register layout and PCI/PCIe capability layout:

1. The chunk starts mid-register, completing masks for `PSWUSCFG0_1_DEVICE_CAP2`.
2. It proceeds through the remainder of the `PSWUSCFG0_1` PCIe capability and extended-capability map.
3. It closes the `PSWUSCFG0_1` 32 GT/s per-lane equalization definitions at lane 15.
4. It declares a new address block comment for `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`.
5. It begins the `BIF_CFG_DEV0_RC1` root-complex configuration-space map and advances through ACS control.
6. It stops after the `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST` shift definitions, before that register's masks and downstream DLF fields.

Any code using these constants supplies the runtime flow externally: read a register at a `cfg...` offset, mask and shift fields for decode, or construct a modified value before writing it back.

## State Represented

The state in this chunk is hardware-visible PCI/PCIe configuration and extended capability state, not driver-owned memory state. Important state categories include:

- Capability advertisement state: supported link speeds, completion timeout ranges, LTR/ARI/ACS/VC/DLF/multicast/margining/16 GT/s/32 GT/s capability bits, requester/completer support, slot capabilities, and supported lane/link features.
- Control state: completion timeout disable/value, ARI forwarding, atomic operation enable/blocking, ID-based ordering, LTR enable, OBFF, link target speed, compliance entry, autonomous speed/width disable, slot power/indicator controls, ACS enable bits, multicast enable bits, ARI forwarding, and link DLF exchange enable.
- Status state: link equalization completion/phases, link training, data link active, slot status, device error status bits, AER error status, DLF remote support validity, margining result fields, and parity mismatch status for 16 GT/s paths.
- Address/window state: root-complex base address registers, I/O and memory base/limit fields, prefetchable window upper/lower fields, ROM base, and bus-number/subordinate-bus windows.
- Diagnostic log state: PCIe AER header logs and TLP prefix logs, lane error status, and per-lane margining status fields.

Many registers have read-only capability/status semantics while adjacent `*_CNTL` or `*_MASK` registers are writable controls. This header does not encode access permissions, so consumers must rely on the hardware specification and offset/header naming.

## Dependencies and Integration Points

Direct dependencies visible from this chunk:

- C preprocessor support for `#define`; there are no include directives in the chunk itself.
- The companion generated offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, which supplies register offsets such as the `cfgPSWUSCFG0_1_*` range beginning near offset-header line 14990 and `cfgBIF_CFG_DEV0_RC1_*` beginning near offset-header line 15180.
- AMDGPU/NBIO register access code outside this header, which must provide the actual indexed config-space read/write mechanism and field manipulation idioms.
- PCI/PCIe architectural definitions: the field names correspond to standard PCI config header fields, PCIe capability structures, AER, ACS, VC, LTR, ARI, DLF, PHY 16 GT/s/32 GT/s, and margining extended capabilities, with AMD-specific namespace prefixes.

Integration is by macro name convention. Register access code must use a matching ASIC generation offset macro and matching sh/mask macro prefix. Mixing `nbio_4_3_0_sh_mask.h` masks with another generation's offsets can silently target the wrong register layout.

## Risks and Edge Cases

- The chunk begins inside `PSWUSCFG0_1_DEVICE_CAP2`; the matching `__SHIFT` definitions and the first masks for that register are in the previous chunk. A merged report must not treat line 61899 as the start of that register definition.
- The chunk ends inside `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST`; the corresponding masks and following DLF capability/status fields are in the next chunk.
- Several names encode wide, multi-bit fields whose mask width matters, such as OBFF, supported link speed, VC arbitration, port arbitration, ACS egress vector size, bus-number windows, memory windows, lane presets, margining payloads, and 32 GT/s equalization status. Incorrect shift/mask pairing can corrupt neighboring fields.
- Some masks use 16-bit-looking values while others use full 32-bit values. Consumers must use a value type wide enough for the register being accessed and avoid sign-sensitive arithmetic.
- Capability/status/control groups share similar names across `PSWUSCFG0_1_*` and `BIF_CFG_DEV0_RC1_*`. A typo that crosses prefixes can compile if a same-shaped macro exists but target the wrong hardware block.
- Per-lane definitions are highly repetitive for lanes 0-15. Generator or manual edits can introduce lane-number mismatches that are hard to notice by inspection.
- The header does not express read-only, write-one-to-clear, reserved, or side-effect semantics. A caller that writes a full register using these masks without preserving reserved/status bits could cause hardware misconfiguration.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `PSWUSCFG0_1_DEVICE_CAP2`, including its `__SHIFT` definitions and initial masks, precedes line 61899.
- Previous broader context: the start of the `PSWUSCFG0_1` register block and earlier PCI config header/core capability fields are outside this range.
- Next chunk: `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST` masks and the rest of the `BIF_CFG_DEV0_RC1` DLF/PHY/link-training definitions continue after line 64332.
- Whole-file merge should reconcile these macros with `nbio_4_3_0_offset.h` to verify that every register name in this range has a matching offset entry where expected.
