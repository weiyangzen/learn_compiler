# Chunk Research: chunk_7b19c931eb54_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 73216-75627

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It contains C preprocessor constants only: 2,170 visible `#define` lines mapping register fields to bit shifts and masks. There are no functions, structs, enums, or executable statements.

The requested range starts in the tail of `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS`, continues through the rest of the `BIFPLR3_0` PCIe/CCIX/ESM/link field definitions visible in this file section, then introduces `addressBlock: nbio_pcie0_bifplr4_cfgdecp`. The `BIFPLR4_0` portion covers a large PCI/PCIe root-port configuration-space namespace from standard PCI config fields through DPC, Root Port PIO, and ESM capability fields. The chunk ends mid-register in `BIFPLR4_0_PCIE_ESM_CAP_7`.

## APIs And Data Defined

- The public API is the generated macro naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The macros define bit positions and masks only. Absolute register offsets are expected from the matching NBIO 7.7.0 offset header.
- `BIFPLR3_0_LANE_3_MARGINING_LANE_CNTL` through `BIFPLR3_0_LANE_15_MARGINING_LANE_STATUS` define per-lane margining controls/status: receiver number, margin type, usage model, and payload fields. The first three visible lines are the end of lane 2 status from the previous chunk.
- `BIFPLR3_0_PCIE_CCIX_*` defines CCIX capability-list/header fields, CCIX capability timing/data-rate support, required/optional ESM capabilities, ESM status/control, and CCIX transaction capability/control fields.
- `BIFPLR3_0_ESM_LANE_0_EQUALIZATION_CNTL_20GT` through lane 15 and `BIFPLR3_0_ESM_LANE_0_EQUALIZATION_CNTL_25GT` through lane 15 define downstream/upstream TX preset fields for 20 GT/s and 25 GT/s equalization.
- `BIFPLR3_0_LINK_CAP_32GT`, `LINK_CNTL_32GT`, and `LINK_STATUS_32GT` expose PCIe 32 GT/s equalization capability, disable/control, modified training sequence, precoding, and equalization status bits.
- `BIFPLR4_0_*` begins with standard PCI/PCI bridge config fields: vendor/device IDs, command/status, revision/class/prog-if, cache/latency/header/BIST, bus numbering, I/O and memory windows, prefetchable windows, capability pointer, ROM base, interrupt line/pin, and bridge extension controls.
- `BIFPLR4_0_PMI_*`, `PCIE_CAP*`, `DEVICE_*`, `LINK_*`, `SLOT_*`, and `ROOT_*` cover power-management capability/status and standard PCIe capability, device, link, slot, and root-port fields including payload sizing, error-report enables, ASPM, link speed/width, slot controls/status, CRS visibility, completion timeout, LTR/OBFF, atomic ops, TPH, target speed, compliance/de-emphasis, and equalization phase state.
- `BIFPLR4_0_MSI_*`, `SSID_*`, `MSI_MAP_*`, `PCIE_VENDOR_SPECIFIC*`, and `PCIE_VC*` define MSI, subsystem ID, MSI mapping, vendor-specific enhanced capability, and virtual-channel capability/control/status/resource fields for VC0 and VC1.
- `BIFPLR4_0_PCIE_DEV_SERIAL_NUM_*` and `BIFPLR4_0_PCIE_ADV_ERR_RPT_*` define device serial-number and Advanced Error Reporting headers, data words, status/mask/severity registers, header logs, root error command/status, error source ID, and TLP prefix logs.
- `BIFPLR4_0_PCIE_SECONDARY_*` and per-lane equalization registers define secondary PCIe extended capability fields, link control 3, lane error status, and lane 0-15 equalization control fields.
- `BIFPLR4_0_PCIE_ACS_*`, `PCIE_MC_*`, `PCIE_L1_PM_SUB_*`, `PCIE_DPC_*`, and `PCIE_RP_PIO_*` define Access Control Services, multicast, L1 PM substate, Downstream Port Containment, and Root Port PIO error reporting fields.
- `BIFPLR4_0_PCIE_ESM_*` defines ESM capability list/header/status/control fields and capability bitmaps. `ESM_CAP_1` through visible `ESM_CAP_7` enumerate one-bit support markers for data-rate points from `8P0G` upward; this chunk ends after the `ESM_26P7G_MASK` line.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants consumed by AMDGPU/NBIO register access code.

Typical consuming flow is:

1. A driver source includes `nbio_7_7_0_sh_mask.h` with its matching register offset definitions.
2. Register helpers or direct call sites combine an offset macro with the generated `*_MASK` and `*__SHIFT` constants.
3. The driver reads, writes, or performs read-modify-write operations on PCIe/NBIO hardware registers.
4. Hardware behavior changes according to the targeted field, such as link training/equalization, bridge decode windows, error reporting, power-management, DPC/PIO handling, ACS/multicast routing, or ESM capability/control state.

Bad constants here do not change C branching directly, but they can make an otherwise valid register update target the wrong bitfield.

## State And Data Effects

- The chunk itself has no mutable software state and performs no I/O.
- Its constants are compile-time metadata for hardware state.
- Consumers may affect PCI bridge command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `SERR_EN`, `INT_DIS`), bridge aperture programming, ROM decode, interrupt pins, power state/PME, PCIe link controls, slot controls, root error reporting, MSI routing data, VC arbitration, and vendor-specific capability fields.
- Error-related fields describe both status and control state: AER uncorrectable/correctable status, masks, severities, header/prefix logs, root error command/status, DPC trigger/status/reason, and Root Port PIO status/mask/severity/sys-error/exception logs.
- Equalization and ESM fields model lane-local presets, current/requested data rates, calibration bits, link reach/retimer bits, and capability bitmaps for multiple speed points.
- Many status fields likely have hardware-specific read/clear or write-one-to-clear semantics, but those semantics are not encoded by these masks.

## Dependencies

- The matching offset file, expected under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/`, supplies register addresses. This chunk only supplies field layouts.
- AMDGPU register helper macros depend on exact token spelling for register and field names when pasting `__SHIFT` and `_MASK` symbols.
- Consumers depend on PCI/PCIe capability semantics, CCIX/ESM semantics, AER/DPC/PIO semantics, and AMD NBIO hardware documentation outside this header.
- Neighbor chunks provide the start of `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS` before line 73216 and the rest of `BIFPLR4_0_PCIE_ESM_CAP_7` plus later definitions after line 75627.
- The generator input or register database that produced these constants is not visible in this chunk.

## Risks And Invariants

- The main invariant is shift/mask fidelity: each `FIELD__SHIFT` must match the bit position implied by its corresponding `FIELD_MASK`.
- Repeated per-lane groups for lanes 3-15, 20 GT/s lanes 0-15, 25 GT/s lanes 0-15, and `BIFPLR4_0_PCIE_LANE_0` through lane 15 should remain structurally identical except for lane number.
- Repeated PCIe error fields across status, mask, severity, sys-error, and exception registers must keep consistent bit positions. A mismatch can silently route, mask, or classify the wrong error.
- The chunk is split at both ends. The initial lane 2 status and final ESM capability 7 definitions are incomplete because of chunk boundaries, not necessarily because the source file is malformed.
- Some register names themselves contain `MASK`, such as `PCIE_UNCORR_ERR_MASK`; generated field-mask macros therefore contain repeated `MASK` tokens. Consumers must use exact generated identifiers rather than trying to derive names heuristically.
- Full-width masks such as `0xFFFFFFFFL` and narrow masks such as `0x0FL`, `0xFFL`, and `0xFFFFL` are intentional width cues in this generated style. Normalizing them could obscure register-field size checks.
- Hardware status/trigger fields such as AER, DPC, PIO logs, PME status, calibration triggers, and equalization controls require semantic handling outside this header. Treating all fields as ordinary read-write bits can be unsafe.

## Unresolved Cross-Chunk References

- Lines before 73216 define the beginning of `BIFPLR3_0_LANE_2_MARGINING_LANE_STATUS` and earlier `BIFPLR3_0` register groups.
- Lines after 75627 continue `BIFPLR4_0_PCIE_ESM_CAP_7`, likely completing remaining ESM capability masks and following register definitions.
- Absolute addresses and address-block offset details require the corresponding `nbio_7_7_0_offset.h` file.
- Actual register access paths, helper macros, and runtime users in AMDGPU/NBIO code are outside this chunk.
- Hardware-reset defaults, write-one-to-clear behavior, reserved-bit handling, and validation against the AMD register database are not visible in this header slice.
