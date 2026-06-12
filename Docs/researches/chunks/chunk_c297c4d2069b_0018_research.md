# Chunk Research: chunk_c297c4d2069b_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 41853-44302

## Scope And Role

This chunk is part of a generated AMDGPU NBIO 7.11.0 register-field mask header. It exports C preprocessor constants for register bit shifts and masks, not callable functions. The macros describe PCIe configuration-space fields for DEV2 root-complex/function blocks:

- Tail of `BIF_CFG_DEV2_RC0` PCIe 16 GT/s equalization and margining definitions.
- Complete visible `addressBlock: nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, covering EPF0 conventional PCI config header fields, PCIe capabilities, MSI/MSI-X, SATA capability, vendor-specific capability, virtual channel, AER, BAR enhanced capability, power budget, DPA, ACS/PASID/LTR/ARI/DLF, 16 GT/s PHY/equalization, margining, and reset-time-reporting definitions.
- Start of `addressBlock: nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, covering EPF1 conventional PCI config fields through the first part of `DEVICE_CNTL2`.

The chunk contains roughly 2,135 `#define` entries and 310 distinct register comment groups within the requested line range.

## APIs And Exports

The public surface is the macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the right-shift amount for a field.
- `<REGISTER>__<FIELD>_MASK` gives the in-place bit mask for that field.
- Register groups are introduced by comments such as `//BIF_CFG_DEV2_EPF0_0_DEVICE_CNTL2`; address-block comments separate larger generated register namespaces.

The visible exported register-field families include:

- `BIF_CFG_DEV2_RC0_LANE_8_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT`, with downstream/upstream 16 GT/s TX preset fields.
- `BIF_CFG_DEV2_RC0_PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, `MARGINING_PORT_STATUS`, per-lane `MARGINING_LANE_CNTL`, per-lane `MARGINING_LANE_STATUS`, `PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, and `RTR_DATA2`.
- `BIF_CFG_DEV2_EPF0_0_*` conventional PCI configuration header macros: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, BARs 1-6, subsystem adapter IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency.
- `BIF_CFG_DEV2_EPF0_0_*` capability blocks for vendor capability, PMI, PCIe, MSI, MSI-X, SATA, vendor-specific enhanced capability, VC, AER, BAR enhanced capability, power budgeting, DPA, secondary PCIe, ACS, PASID, LTR, ARI, data link feature, 16 GT/s PHY, lane margining, and reset-time reporting.
- `BIF_CFG_DEV2_EPF1_0_*` conventional PCI and PCIe capability fields from vendor/device ID through `DEVICE_CNTL2`.

Consumers are expected to include this header together with companion offset/index headers for NBIO 7.11.0. Driver code can then compose or decode register values using the standard pattern:

```c
field = (value & BIF_CFG_DEV2_EPF0_0_DEVICE_CNTL2__LTR_EN_MASK) >>
        BIF_CFG_DEV2_EPF0_0_DEVICE_CNTL2__LTR_EN__SHIFT;
```

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order:

1. Continue the `BIF_CFG_DEV2_RC0` register namespace from a prior chunk, starting inside lane 8 16 GT/s equalization.
2. Finish the visible RC0 PCIe margining and RTR capability definitions.
3. Enter `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` at line 42215 and emit EPF0 register-field masks in PCI config-space/capability-list order.
4. Enter `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp` at line 43917 and begin the same EPF-style sequence for EPF1.
5. Stop at line 44302 while still inside the EPF1 `DEVICE_CNTL2` mask definitions.

Runtime behavior is supplied by external AMDGPU code that reads/writes NBIO registers. This header only supplies the constants those accessors need.

## State And Data Model

The represented state is hardware register state:

- PCI command/status enables and errors: I/O, memory, bus master, SERR, interrupt disable, target/master abort, system error, and interrupt status bits.
- PCIe device/link capability and control: payload size, read request size, FLR, relaxed/no-snoop ordering, extended tags, LTR, ARI, atomic operations, OBFF, completion timeout, supported link speeds, negotiated width, training, data link active, bandwidth notifications, and equalization controls.
- Power management: PMI power state, PME enable/status, data select/scale, D1/D2 and PME support, bus power enable, power budget entries, and dynamic power allocation substates.
- Interrupt capabilities: MSI and MSI-X control, table/PBA layout, mask/pending bits, and 32/64-bit message data/address fields.
- Error reporting: AER uncorrectable/correctable status, masks, severities, ECRC capability/control, header logs, and TLP prefix logs.
- Isolation/routing capabilities: ACS, PASID, LTR, ARI, virtual channels, data link feature exchange, BAR sizing/control, and reset time reporting.
- PCIe physical/link tuning: 8 GT/s and 16 GT/s lane equalization presets, per-lane margining command/status payloads, lane error status, local/RTM parity mismatch, and link status at 16 GT/s.

Most lane and capability groups are repeated with identical field layouts across lanes 0-15 or BARs 1-6. The numeric masks indicate field width and position; no symbolic enum values for field meanings are defined here.

## Dependencies And Integration

This header depends on the C preprocessor only. Its practical dependencies are external:

- Companion generated headers usually provide register offsets/addresses for the same `BIF_CFG_DEV2_*` register names.
- AMDGPU register helper macros/functions consume these `_MASK` and `__SHIFT` constants when packing or unpacking hardware values.
- PCIe specification semantics are implicit in field names such as `FLR_CAPABLE`, `LTR_SUPPORTED`, `ACS_VIOLATION`, `PME_STATUS`, `OBFF_EN`, and `SUPPORTED_LINK_SPEED`; this header does not document legal values or side effects.
- The namespace encodes hardware block identity (`DEV2`, `RC0`, `EPF0_0`, `EPF1_0`) and must align with generated offset headers and ASIC register XML/source data.

The file is likely included transitively by AMDGPU NBIO/PCIe management code. Because it is a generated mask file, downstream code should not infer register addresses from declaration order in this chunk.

## Risks And Edge Cases

- The chunk begins mid-register group: line 41853 is not the start of `BIF_CFG_DEV2_RC0_LANE_8_EQUALIZATION_CNTL_16GT`. Any merged report should reconstruct lane 8 from the prior chunk.
- The chunk ends mid-register group: `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL2` continues after line 44302 with masks for emergency power reduction, ten-bit tag requester enable, OBFF, and end-to-end TLP prefix blocking, followed by more EPF1 capability registers.
- Repetitive generated definitions create copy/paste risk if manually modified. Lane-number, function-number, field-name, shift, and mask suffixes must stay synchronized.
- Some field names include `MASK` as part of the register field name, producing macro suffixes like `__DLP_ERR_MASK_MASK`. This is intentional for registers that mask AER status bits, but can confuse simple parsers that assume a single trailing `_MASK`.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` use an `L` suffix. On unusual C ABIs where `long` is 32-bit signed, callers must avoid signed overflow assumptions and should rely on the kernel's existing unsigned register types.
- Hardware side effects are not visible here. For example, status bits may be write-one-to-clear, FLR initiation may trigger reset behavior, and link retrain/control bits can affect PCIe training; these semantics must come from PCIe/NBIO documentation or call-site conventions.
- The macros expose field positions, not validation. Callers must clamp field values before shifting them into masks.

## Unresolved Cross-Chunk References

- Previous chunk: full definitions for `BIF_CFG_DEV2_RC0_LANE_0_EQUALIZATION_CNTL_16GT` through the first line of lane 8 are outside this range. This chunk sees only lane 8 `USP_16GT_TX_PRESET` shift/masks and lanes 9-15.
- Previous chunks likely contain earlier `BIF_CFG_DEV2_RC0` conventional PCIe capability and AER definitions that contextualize the RC0 margining/RTR tail visible here.
- Next chunk: the remainder of `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, and the rest of the EPF1 capability sequence are outside this range.
- Companion non-mask headers are needed to map these register names to actual MMIO/config-space offsets.
- Call sites using these macros are not visible in this chunk, so actual read/write ordering, locking, reset sequencing, and error handling remain unresolved.
