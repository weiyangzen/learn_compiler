# Chunk Research: chunk_2300a71c2022_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 24445-26849

## Scope

This chunk is part of a generated AMD NBIO 7.0 register field mask header. It contains C preprocessor constants only; there are no functions, structs, inline helpers, branches, or runtime side effects in this line range.

The API surface is the generated macro convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

These macros are normally paired with register address macros from `nbio_7_0_offset.h`, where matching names are prefixed with `cfg`, and then consumed by AMDGPU/NBIO code through existing register read/write and field packing helpers.

## Major Register Groups

### BIFPLR5 PCI/PCIe configuration space, lines 24445-26099

This section continues the `nbio_pcie0_bifplr5_cfgdecp` address block that starts before this chunk. The first visible register, `BIFPLR5_0_PMI_CAP`, is split by the chunk boundary: `VERSION__SHIFT` and the register comment are immediately before line 24445, while the remaining power-management capability fields and all masks are visible here.

Covered `BIFPLR5_0` groups include:

- PCI power-management capability and status/control fields: PME clock/init/current/support bits, power state, PME enable/status, data select/scale, B2/B3 support, bus power enable, and PMI data.
- PCIe capability, device, link, slot, root, and PCIe 2.0 extended fields: payload/read request sizes, error reporting enables, relaxed ordering/no-snoop, function-level reset, link speed/width/status, ASPM and L1 exit latency, slot hotplug/power/interlock indicators, root PME/error controls, atomic operation capability/control bits, target link speed, equalization, and de-emphasis controls.
- MSI, SSID, and MSI-map capabilities: MSI enable, multiple-message capability/enable, 64-bit addressing, per-vector masking capability, MSI message address/data fields, subsystem vendor/device IDs, and MSI remap address fields.
- Vendor-specific, virtual-channel, and device-serial-number extended capabilities: enhanced capability list IDs/versions/next pointers, vendor-specific scratch fields, VC arbitration/resource capability/control/status, and 64-bit serial number halves.
- Advanced Error Reporting fields: uncorrectable/correctable error status and masks, uncorrectable severity, AER capability/control, header logs, root error command/status, source IDs, and TLP prefix logs.
- PCIe secondary, lane equalization, ACS, multicast, L1 PM substate, Downstream Port Containment, RP PIO, and ESM capability fields: lane error status, per-lane downstream/upstream preset controls, ACS capability/control bits, multicast base/limit/receive/block/overlay BAR fields, L1.1/L1.2 and common-mode restore timing controls, DPC trigger/status/error source fields, RP PIO status/mask/severity/sys-error/exception/log fields, and Electrical Service Module capability vectors.

The `BIFPLR5_0_PCIE_ESM_CAP_1` through `BIFPLR5_0_PCIE_ESM_CAP_7` registers are especially dense. They define lane-oriented advertised capability bits for link speeds, widths, presets, voltage boost, retimer presence, ESM reachability, and timing fields. The sequence completes in this chunk just before the next address block begins.

### Start of BIFPLR6 PCI/PCIe configuration space, lines 26100-26849

Line 26100 starts a new generated address block, `nbio_pcie0_bifplr6_cfgdecp`. The visible `BIFPLR6_0` macros mirror the same PCI/PCIe configuration-space layout used for `BIFPLR5_0`, beginning with conventional PCI header fields and continuing into early PCIe extended capabilities.

Covered `BIFPLR6_0` groups include:

- Standard PCI configuration header fields: vendor/device IDs, command/status, revision/interface/class fields, cache line, latency, header type, BIST, bridge bus numbers, I/O and memory base/limit windows, prefetchable windows, capability pointer, interrupt line/pin, IRQ bridge control, and extended bridge control.
- Power-management and PCIe core capability fields: PMI capability/status, PCIe capability list/header, device capabilities/control/status, link capabilities/control/status, slot capabilities/control/status, root controls/status, and PCIe 2.0 device/link/slot extensions.
- MSI, SSID, MSI-map, vendor-specific, virtual-channel, and device-serial-number capabilities using the same field vocabulary as the `BIFPLR5_0` block.
- The beginning of AER uncorrectable error status for `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS`, including shifts for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic egress blocked, TLP prefix blocked, and poisoned-TLP egress blocked status bits.

`BIFPLR6_0_PCIE_UNCORR_ERR_STATUS` is incomplete at the end of this chunk. Lines 26841-26849 provide masks only through `MAL_TLP_STATUS_MASK`; the remaining masks continue after line 26849.

## Control Flow and State

There is no executable control flow in this chunk. The effective flow is external: C source files include this header, combine these masks and shifts with NBIO register addresses, and then read, write, or test PCI/PCIe configuration fields through AMDGPU register access paths.

The represented state is hardware configuration and status state, not software-owned memory:

- Configuration/control state: PCI command bits, bridge windows, device/link/slot/root controls, MSI enable/address/data, ACS controls, multicast windows, L1 PM substate controls, DPC controls, RP PIO masks, and ESM controls.
- Capability/advertisement state: PCIe device/link/slot capabilities, secondary capabilities, atomic operation capabilities, VC resources, ACS/MC/L1PM/DPC/ESM capability registers, lane equalization presets, and serial number fields.
- Status/error state: PCI status, PME status, link training/data-link-active indicators, slot event status, root PME/error status, AER correctable and uncorrectable errors, DPC status, RP PIO status/exception logs, and ESM status.
- Log/address state: MSI map address registers, AER header/TLP prefix logs, RP PIO header/prefix/implementation logs, multicast BAR and block registers, and bridge base/limit registers.

## Dependencies

- The outer include guard, copyright, and earlier generated address blocks are outside this chunk.
- Register address definitions are in the matching `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` file, where these fields correspond to `cfgBIFPLR5_0_*` and `cfgBIFPLR6_0_*` addresses.
- Direct local include users visible in the tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- Runtime meaning depends on PCI/PCIe capability semantics, AMD NBIO hardware documentation, and surrounding AMDGPU register access helpers. The macros themselves do not encode read-only, write-one-to-clear, sticky, reset-default, sequencing, or privilege semantics.

## Risks

- This is generated hardware contract data. Manual edits can silently corrupt PCIe/NBIO register programming while still compiling cleanly.
- The chunk mixes control, status, capability, and log fields under the same macro style. Callers must know the register access semantics from the hardware block and PCIe specification; the masks alone do not indicate whether a field is safe to write.
- Many AER, DPC, RP PIO, ESM, ACS, multicast, lane equalization, and L1 PM substate fields affect link training, error handling, power management, or containment behavior. Incorrect writes can break PCIe enumeration, link stability, interrupt delivery, error recovery, or power-state transitions.
- Several masks use high bits, including `0x80000000L` and full-width `0xFFFFFFFFL` values. Consumers should keep using unsigned register-sized values and existing kernel bitfield idioms to avoid signedness or truncation surprises.
- `BIFPLR5_0` and `BIFPLR6_0` define nearly mirrored register layouts. Copy/paste or generated-name mistakes can target the wrong port/function while using otherwise plausible field names.
- Chunk boundaries split register definitions. A parser or reviewer using only this chunk must not assume the first and last visible registers are complete.

## Unresolved Cross-Chunk References

- `BIFPLR5_0_PMI_CAP` starts before line 24445 with the register comment and `VERSION__SHIFT`; this chunk starts at `PME_CLOCK__SHIFT`.
- The `nbio_pcie0_bifplr5_cfgdecp` address-block comment appears before this chunk, at line 24256.
- `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS` continues after line 26849 with the remaining status masks beginning at `ECRC_ERR_STATUS_MASK`, followed by the related uncorrectable error mask/severity registers.
- Later `BIFPLR6_0` PCIe extended capability groups after AER are outside this chunk.
- Runtime consumers and exact register access sequencing are outside this generated mask header.
