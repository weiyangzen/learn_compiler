# Chunk Research: chunk_4d6b44b4f8fb_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 119084-121504

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header section. It contains preprocessor constants only: no functions, structs, enums, storage objects, inline helpers, conditional compilation, or executable code.

The requested range contains 2,166 `#define` lines across 253 visible register groups. It starts inside the tail of `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT`, continues through the end of the `BIFPLR3_1` 25GT equalization and CCIX transport fields, then enters `// addressBlock: nbio_pcie0_bifplr4_cfgdecp` and covers a large portion of the `BIFPLR4_1` PCIe root/bridge configuration-space field map. It ends inside `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`.

## APIs And Data Defined

The exported API is a generated macro convention:

- `BIFPLR*_1_<REGISTER>__<FIELD>__SHIFT`: bit offset for a named register field.
- `BIFPLR*_1_<REGISTER>__<FIELD>_MASK`: field mask for extracting or preparing that field.
- Register comment markers such as `//BIFPLR4_1_LINK_STATUS` group macros by hardware register.
- The address-block marker `// addressBlock: nbio_pcie0_bifplr4_cfgdecp` identifies the following `BIFPLR4_1` fields as part of the PCIe0 BIF PLR4 config decode block.

Major field families visible in this chunk:

- Tail of `BIFPLR3_1` ESM lane equalization fields: 20GT lane 11 masks, 20GT lanes 12-15 shift/mask pairs, full 25GT lanes 0-15 shift/mask pairs, and CCIX optimized TLP format capability/control bits.
- Standard PCI/PCIe bridge configuration fields for `BIFPLR4_1`: vendor/device IDs, command/status, revision/class/header/BIST, primary/secondary/subordinate bus numbers, I/O and memory base/limit windows, prefetchable windows, ROM base, interrupt line/pin, bridge controls, capability pointers, adapter ID, power-management capability/status/control, MSI and SSID capability groups, and MSI mapping capability fields.
- PCIe capability fields: device/link/slot/root capabilities, controls, and statuses; capability version/type/slot indicators; payload/read-request sizes; error reporting enables; link speed/width, ASPM, clock, retrain, bandwidth notification, equalization, slot power, hot-plug, and root event bits.
- PCIe extended capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, L1 PM substate, DPC, RP PIO, ESM, data-link feature, 16GT PHY, and margining capability blocks.
- AER fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header and TLP prefix logs, root error command/status, and error source ID.
- Per-lane equalization fields: PCIe lane 0-15 equalization control at the generic PCIe capability level and lane 0-15 16GT equalization controls, usually with downstream/upstream TX preset fields in low/high nibbles.
- ESM fields: capability list and headers, status/control, and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7` bitmaps for supported rates from 8.0G through 28.0G in 0.1G increments, represented as dense one-bit support flags.
- Data link feature fields: local/remote DLF support bitmaps and validity/exchange-enable bits.
- 16GT PHY fields: capability-list metadata, reserved link capability/control words, 16GT equalization status, local/RTM parity mismatch status, and lane 0-15 16GT TX preset controls.
- Margining fields: capability-list metadata, port capability/status, and lane 0-15 margining control/status registers. Lane margining control/status fields repeat receiver number, margin type, usage model, and payload fields with masks `0x0007`, `0x0038`, `0x0040`, and `0xFF00`.

## Control Flow

There is no runtime control flow in this chunk. The file section has no calls, branches, loops, read-modify-write helpers, polling logic, locking, or sequencing.

The only ordering is generated register-map order:

1. Finish `BIFPLR3_1` high-speed ESM equalization and CCIX transport fields.
2. Start the `BIFPLR4_1` config decode address block with conventional PCI bridge configuration-space fields.
3. Walk through PCIe base capability, MSI/SSID, vendor-specific, VC, serial-number, and AER extended-capability fields.
4. Define secondary PCIe, per-lane equalization, ACS, multicast, L1 PM substate, DPC, RP PIO, ESM, DLF, 16GT PHY, and margining field maps.
5. End mid-register at the first four `__SHIFT` definitions for `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`.

Any actual programming order, access width, write-one-to-clear behavior, reset sequencing, timeout, or reserved-bit preservation rule must come from consumers and hardware documentation, not this header.

## State And Data Effects

This chunk has no direct state effects. It defines compile-time numeric constants only and does not read or write MMIO, allocate memory, mutate software state, or emit executable code.

The constants indirectly affect hardware state when used with register offsets and AMDGPU/NBIO register access helpers. The represented fields can control or observe:

- PCI bridge enablement, bus mastering, memory/I/O decode windows, interrupt routing, bridge errors, and power management state.
- PCIe device/link/slot/root behavior, including payload sizing, link retraining, ASPM, common clocking, equalization, hot-plug, bandwidth management, PME, and error-reporting controls.
- AER and DPC status/mask/severity/reporting state, including fatal/non-fatal/correctable errors, header logs, prefix logs, root error summaries, RP PIO masks/severity/syserror/exception controls, and source IDs.
- ACS, multicast, L1 PM substate, DLF, ESM, 16GT equalization, parity-mismatch status, and receiver margining state.
- Per-lane TX preset values for 20GT, 25GT, generic PCIe equalization, and 16GT PHY equalization. The common pattern is DSP/downstream preset in bits 3:0 and USP/upstream preset in bits 7:4.

Incorrect shift or mask use would normally compile cleanly while targeting the wrong hardware bits. Likely failures include disabled decode, bad bridge windows, broken link training/equalization, misreported or uncleared PCIe errors, incorrect DPC or RP PIO handling, unsupported ESM/DLF interpretation, or invalid margining commands/status extraction.

## Dependencies

Visible and inferred dependencies:

- This header provides field-level shifts and masks only. Corresponding register offsets are expected in adjacent generated NBIO headers, especially `nbio_7_2_0_offset.h`.
- Consumers are expected to combine these macros with AMDGPU/NBIO MMIO or config-space access helpers. This chunk does not define register addresses, instances, base addresses, read/write helpers, or field packing helpers.
- The definitions depend on an external hardware register database or generator for bit layout accuracy. Reset values, access permissions, side effects, legal encoded values, sticky-bit semantics, and reserved-bit write rules are not visible here.
- PCIe capability-chain correctness depends on adjacent offset/header definitions: `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields expose the layout, but the actual capability offsets and traversal logic are outside the range.
- Repeated lane families depend on cross-register consistency. This chunk shows many 0-15 lane patterns, but validation against all other BIFPLR instances and complete lanes requires adjacent chunks or the generator source.

## Risks And Invariants

- Boundary risk: line 119084 starts after the `__SHIFT` definitions for `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT`; only its two mask macros are in this chunk.
- Boundary risk: line 121504 stops before the mask definitions for `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS`; only its shift definitions are visible.
- These macros are untyped integer constants. They provide no range checking before callers shift user or firmware values into a field.
- Many status fields are likely sticky, write-one-to-clear, read-only, or hardware-updated, but this header does not encode those access semantics. Full-register writes using masks from this file can be unsafe unless callers preserve reserved and status bits correctly.
- Several fields are broad bitmaps, especially AER masks/severities, ESM speed support bits, DLF support bits, and RP PIO status/mask/severity groups. Treating bitmap fields as scalar enums would lose information.
- Repeated lane and direction naming is easy to confuse: `DSP` versus `USP`, `CNTL` versus `STATUS`, generic equalization versus `16GT` equalization, and lane numbers 0-15 all share similar masks and shifts.
- Reserved fields are explicitly named in places, for example `LINK_CAP_16GT` and `LINK_CNTL_16GT` are all-reserved masks. Callers should not infer writability from the presence of a mask.
- PCIe capability and extended-capability fields mirror architectural concepts, but the AMD-specific block and generated names may not match generic Linux PCI struct names one-to-one.

## Unresolved Cross-Chunk References

- The complete `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT` group begins before line 119084.
- Earlier `BIFPLR3_1` ESM 20GT lane 0-10 fields and surrounding BIFPLR3 address-block context are outside this chunk.
- `BIFPLR4_1_LANE_15_MARGINING_LANE_STATUS` continues after line 121504 with its mask definitions and possibly subsequent register groups.
- Register offsets, include guards, generation metadata, base-address/instance mappings, and any accessor macros live outside the requested range.
- Legal values for presets, payload sizes, link speeds, error bits, DPC/RP PIO controls, ESM support bits, DLF support bits, and margining commands/status payloads require hardware documentation or consuming driver code.
