# Chunk Research: chunk_1799a481a02e_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 84980-87376

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 shift/mask register header. It contains C preprocessor constants only: field shift macros named `REGISTER__FIELD__SHIFT` and field mask macros named `REGISTER__FIELD_MASK`, with generated `//REGISTER` comments delimiting register groups. There are no functions, structs, enums, storage objects, conditionals, loops, or executable statements in this range.

The visible range contains 2,175 `#define` lines across 219 register groups: 1,080 `__SHIFT` definitions and 1,095 `_MASK` definitions. The mismatch is caused by chunk boundaries. The chunk starts inside `BIF0_SWRST_COMMAND_1`, after the earlier `RESETPCS*`, `SWITCHCLK`, and `RESETAXIMST` shift definitions, but it includes that register's masks. It ends inside `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION`, before the final memory-completion exception masks and before the following PIO log registers.

The first part covers BIF0 reset, reset-control, clock/power-management, SMN aperture, lane count, SMU handshake/status, PCIe master/slave, link-control CPM, RX margining, TX tracking/power/status, master control, HIP, fenced, and TXCLK performance-counter fields. At line 85935 the visible address-block context switches to `nbio_pcie1_bifplr0_cfgdecp`, after which the chunk covers the `BIFPLR0_1_*` PCI/PCIe configuration-space field map from conventional PCI header fields through PCIe capabilities, MSI, vendor-specific capabilities, virtual channels, device serial number, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substates, DPC, and the beginning of root-port PIO error handling.

## APIs And Data Defined

The public API surface is the generated macro namespace consumed by AMDGPU register helpers and direct bit operations. Callers pair these field constants with matching register offsets from `nbio_7_7_0_offset.h`, then use helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, or raw `mask`/`shift` arithmetic.

Major visible macro families include:

- `BIF0_SWRST_COMMAND_1` and `BIF0_SWRST_CONTROL_0` through `BIF0_SWRST_CONTROL_6`: reset command bits, reset clock-enable/control bits, automatic-test enables, and write-enable style fields for ports, PCS lanes, AXI interfaces, PCFG/LNCT/MNTR/HLTR/CPM/PHY, strap-valid, and BIF0 global/core/register/PHY/config reset domains.
- `BIF0_CPM_CONTROL`, `BIF0_CPM_SPLIT_CONTROL`, `BIF0_CPM_CONTROL_EXT`, `BIF0_LC_CPM_CONTROL_0`, and `BIF0_LC_CPM_CONTROL_1`: dynamic clock gating, L1/L1.1/L1.2 power gating, gate latency, idle status, refclk behavior, link-power-management, L0s/L1 entry, timer, and link-side clock/power controls.
- SMN/SMU/interrupt handshake fields: `BIF0_SMN_APERTURE_ID_A/B`, `BIF0_SMU_HP_STATUS_UPDATE`, `BIF0_HP_SMU_COMMAND_UPDATE`, `BIF0_SMU_HP_END_OF_INTERRUPT`, and SMU interrupt-pin sharing indicators.
- BIF0 PCIe operational fields: `BIF0_PCIE_PGMST_CNTL`, `BIF0_PCIE_PGSLV_CNTL`, RX margining capability/settings, presence detect select, debug control, TX last TLP and tracking registers, TX power/status/attribute controls, bandwidth-by-unitid, master controls, master error controls, HIP registers, fenced registers, and TXCLK performance counters.
- `BIFPLR0_1_*` conventional PCI/PCIe config fields: vendor/device IDs, command/status, class/revision/header/BIST, bus numbers, I/O/memory/prefetchable windows, ROM, interrupts, bridge control, vendor and power-management capabilities, PCIe capability, device/link/slot/root capability-control-status groups, and PCIe capability version 2 fields.
- `BIFPLR0_1_*` interrupt and extended capability fields: MSI message control/address/data, subsystem ID, MSI map, vendor-specific enhanced capability, virtual-channel resources, device serial number, advanced error reporting, root error command/status, error source ID, TLP prefix logs, secondary PCIe capability, lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substate, DPC, and root-port PIO status/mask/severity/sys-error/exception fields.

The `BIFPLR0_1_PCIE_RP_PIO_*` fields near the end use repeated completion-error names for configuration, I/O, and memory transactions: `CFG_UR_CPL`, `CFG_CA_CPL`, `CFG_CTO`, `IO_UR_CPL`, `IO_CA_CPL`, `IO_CTO`, `MEM_UR_CPL`, `MEM_CA_CPL`, and `MEM_CTO`.

## Control Flow

There is no local runtime control flow. The only ordering is generated declaration order: a register comment, the visible `__SHIFT` macros for that register, and then the visible `_MASK` macros for the same register.

The indirect consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h` header.
2. NBIO code selects a register address using `reg...` constants from the offset header.
3. Code reads, writes, or read-modify-writes the register through SOC15 or PCIe-port access helpers.
4. Field helpers or direct bit operations use this chunk's masks and shifts to encode controls or decode status.

Active consumers visible in `nbio_v7_7.c` include `BIF0_CPM_CONTROL` masks for medium-grain BIF clock gating, `BIF0_PCIE_TX_POWER_CTRL_1` masks for light-sleep setup, and `BIF0_PCIE_MST_CTRL_3` fields for master-side request-size policy. Most `BIFPLR0_1_*` PCIe capability and error-reporting fields are exported for use by generated-table consumers or future NBIO/PCIe code, but their policy is not encoded in this header.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe bit layouts for mutable NBIO/BIF/PCIe hardware registers.

State represented by these fields includes:

- Reset command/control state for BIF0 ports, PCS lanes, AXI paths, configuration blocks, monitor/halt/control blocks, PHY, strap-valid handling, and reset-domain enablement.
- Clock and power state for LCLK, TXCLK, REFCLK, L1/L1.1/L1.2 power gating, clock-gate latencies, link idle conditions, CPM controls, and light-sleep related TX power behavior.
- PCIe link/transaction state such as RX margining settings, presence detect selection, TX tracking, last-TLP capture, master request sizing/attributes, bandwidth accounting, HIP debug registers, and TXCLK performance counters.
- PCI/PCIe configuration state for the `BIFPLR0_1` port, including command/status bits, bus/window decoding, PM capability state, PCIe device/link/slot/root controls, MSI message state, ACS controls, multicast controls, L1 PM substate controls, DPC state, AER status/masks/severities/logs, and root-port PIO error classification.

The macros are layout metadata, not reset values or access permissions. A field may be read-only capability, read/write control, sticky status, write-one-to-clear status, full-width log payload, or reserved hardware-defined state depending on the register semantics outside this chunk.

## Dependencies

- The direct C include consumer in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`.
- Matching register addresses and base indices are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; examples for this chunk include `regBIF0_SWRST_COMMAND_1`, `regBIF0_SWRST_CONTROL_0` through `regBIF0_SWRST_CONTROL_6`, `regBIF0_CPM_CONTROL`, `regBIF0_LC_CPM_CONTROL_0/1`, `regBIFPLR0_1_COMMAND`, `regBIFPLR0_1_DEVICE_CAP2`, `regBIFPLR0_1_PCIE_UNCORR_ERR_STATUS`, and `regBIFPLR0_1_PCIE_RP_PIO_*`, all using base index `5` in the offset header.
- Generic AMDGPU register helpers provide the functional dependency: `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and PCIe-port access helpers.
- Hardware semantics come from the generated AMD NBIO 7.7.0 register database and PCI/PCIe specifications. This chunk records field positions and masks, but not legal values, side effects, reset values, access widths, or sequencing constraints.
- Related generated headers for other NBIO generations contain similar names and repeated PCIe capability shapes, but they are not interchangeable with this NBIO 7.7.0 contract.

## Risks And Invariants

- Exact numeric fidelity is the core invariant. A one-bit shift or mask error can make driver code program or report the wrong reset, clock-gating, link, MSI, AER, ACS, DPC, or PIO error field while still compiling.
- Shift/mask pairs must remain synchronized. Single-bit masks should correspond to `1 << SHIFT`; multi-bit masks must preserve the hardware-defined width and position.
- The generated names are part of the API. Token-pasting helpers depend on exact register and field tokens, including forms where the field name itself contains words such as `MASK`, `STATUS`, `CAP`, or `CNTL`.
- This range mixes internal BIF0 control registers with `BIFPLR0_1` PCIe configuration-space fields. Similar-looking PCIe field names must be paired with the matching register prefix and offset; a field from one register family cannot be safely reused with another address.
- PCIe status and error fields may be write-one-to-clear or sticky, while capability fields may be read-only. The header does not encode that policy, so write paths must come from driver code or hardware documentation.
- Repeated lane and virtual-channel groups are index-sensitive. Lane equalization controls for lanes 0-15 and VC0/VC1 resource controls have near-identical layouts; generated prefix or lane-number drift would be hard to catch by compilation alone.
- Full-width masks such as header/TLP/prefix/log payload fields and high-bit masks with `L` suffix are intentional generated C constants. Ad hoc signed arithmetic or narrow local types around these values would be brittle.
- Chunk-local completeness checks must account for boundaries: this range starts and ends inside register groups and therefore intentionally has unpaired shifts/masks at both edges.

## Unresolved Cross-Chunk References

- `BIF0_SWRST_COMMAND_1` begins before line 84980. The register comment and earlier shift definitions for `RESETPCS0` through `RESETPCS15`, `SWITCHCLK`, and `RESETAXIMST` are outside this chunk.
- The previous chunk also contains earlier BIF0/NBIO generated context, file-level guard/license material, and likely preceding reset/control register groups needed for a full file-level narrative.
- `BIFPLR0_1_PCIE_RP_PIO_EXCEPTION` continues after line 87376 with the `MEM_UR_CPL`, `MEM_CA_CPL`, and `MEM_CTO` masks. The following chunk starts the PIO header log and prefix log registers.
- The report cannot resolve absolute hardware access behavior from this chunk alone. Register offsets, base-index calculations, access methods, reset defaults, write-clear semantics, and legal enum values require `nbio_7_7_0_offset.h`, sibling generated default/SMN headers, hardware documentation, and consuming driver code.
- Most `BIFPLR0_1_*` PCIe capability and error fields have no visible call sites inside this chunk; their runtime behavior must be resolved from adjacent NBIO/PCIe code or generated-table consumers.
