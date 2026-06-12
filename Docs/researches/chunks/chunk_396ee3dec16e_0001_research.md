# Chunk Research: chunk_396ee3dec16e_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 1-2467

## Scope

This chunk is the opening segment of a generated AMD NBIO 7.0 register shift/mask header. It starts with the AMD permissive license, opens the include guard `_nbio_7_0_SH_MASK_HEADER`, and then exposes preprocessor constants for bitfield positions and masks. There are no C functions, structs, enums, executable statements, or storage definitions in this range.

## API Surface

The exported API is a flat macro namespace. Each hardware register field generally has two macros:

- `...__FIELD__SHIFT`: bit offset for the field.
- `...__FIELD_MASK`: bit mask for the field value in the containing register.

Visible address-block groups:

- `nbio_iohub_nb_nbcfg_nb_cfgdec` at lines 25-214: `NB_NBCFG0_*` PCI configuration, SMN index/data windows, scratch registers, DRAM slot registers, index/data mutexes, and performance counter control fields.
- `nbio_iohub_iommu_l2_iommul2cfg` at lines 217-655: `IOMMU_L2_0_*` PCI config, IOMMU capability, MSI, MSI mapping, MMIO-control, range, DSFX/DSSX/DSCX dummy, poison/DVM, IOHC stall, and SMMU ID register fields.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` at lines 659-1815: a mostly complete `BIF_CFG_DEV0_RC0_*` PCIe root-complex capability map, including standard config, bridge windows, PM, PCIe capability, MSI, SSID, MSI map, vendor-specific capability, virtual channel, device serial number, AER, link equalization lanes 0-15, and ACS fields.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` begins at line 1818 and continues through the chunk boundary: `BIF_CFG_DEV1_RC0_*` repeats the same root-complex style layout through `PCIE_VC0_RESOURCE_CAP` shift definitions.

Representative register families visible in the chunk:

- PCI identity/configuration: vendor ID, device ID, command, status, revision, class/prog interface, cache line, latency, header, BIST.
- Bridge/resource windows: base address, bus numbering, I/O base/limit, memory base/limit, prefetchable base/limit, interrupt line/pin, bridge control.
- Power and interrupt capabilities: PMI, MSI, MSI address/data, MSI mapping, PME/root status.
- PCIe control/status: device/link/slot/root capability and control/status registers, PCIe capability version/type, link speed/width, payload/read request sizes, LTR, OBFF, ARI, atomic operation support.
- Error reporting: AER uncorrectable/correctable status, masks, severity, header logs, root error command/status, error source IDs, TLP prefix logs.
- Virtual channel and link training: VC capability/control/status, VC0/VC1 resources for device 0, lane error status, and per-lane equalization controls for lanes 0-15.
- IOMMU/SMMU capability: IOMMU base/range/misc capability fields, MMIO control feature flags, SMMU IDR/IIDR/AIDR capability fields.

## Control Flow

There is no runtime control flow. The only compile-time control structure in this chunk is the include guard opened at lines 21-22. The closing `#endif` is outside this range.

The comments group macros by register and address block, but they do not affect compilation. Consumers are expected to combine `_SHIFT` and `_MASK` constants with register reads/writes elsewhere.

## State Model

This header does not own mutable program state. It models hardware state by naming bit positions in NBIO, IOMMU, SMMU, PCI, and PCIe configuration/MMIO registers.

Important state categories represented here:

- Enable/control bits such as PCI command enables, bus mastering, MMIO enable, PME, MSI, SERR, link retrain/disable, ACS controls, and IOMMU enable.
- Status bits such as master/target abort, parity/system errors, PCIe link training, DL active, PME pending/status, AER error status, VC negotiation pending, and lane equalization status.
- Address/range fields such as DRAM top/base, IOMMU MMIO base high/low, MSI address/data, bridge I/O and memory windows, and MSI mapping address.
- Capability descriptors such as PCIe capability headers, SMMU feature ID registers, IOMMU feature flags, VC capabilities, ACS capabilities, and AER capabilities.
- Indexed access helpers such as `NB_NBCFG0_NB_SMN_INDEX_*`, `NB_NBCFG0_NB_SMN_DATA_*`, and `NB_NBCFG0_NB_INDEX_DATA_MUTEX*`, which imply external users must serialize indexed register access correctly.

## Dependencies

Visible dependencies are minimal:

- No `#include` directives appear in this chunk.
- The macros depend on consumers knowing the corresponding register addresses, likely from companion NBIO register offset headers or generated register access helpers elsewhere in the AMDGPU tree.
- The macro naming contract depends on AMD register generator conventions: register prefix, field name, `__SHIFT`, and `_MASK`.
- Numeric constants use C integer literals with an `L` suffix for masks; callers must use types wide enough for 32-bit register masks.

## Risks

- Because this is a generated hardware contract, incorrect edits can silently corrupt register access throughout AMDGPU NBIO/IOMMU/PCIe code.
- Reserved fields are named and masked in several places. Generic read-modify-write code must preserve reserved bits unless hardware documentation says otherwise.
- Many status bits are likely write-1-to-clear or hardware-updated in the real registers; this header does not encode access semantics, so users must rely on register documentation or higher-level accessors.
- The `NB_NBCFG0_NB_INDEX_DATA_MUTEX*` fields indicate potential synchronization requirements for indexed data windows; using the SMN index/data macros without the proper mutex protocol can race other firmware/driver paths.
- Device 0 and device 1 register families have nearly identical macro shapes. Copy/paste use of a `DEV0` macro against a `DEV1` register, or the inverse, would compile but target the wrong bitfield namespace.
- The chunk contains only masks/shifts, not register offsets. A mask can be correct while a caller still uses it with an incompatible register address from another generation or block.

## Unresolved Cross-Chunk References

- The include guard opened at line 21 is not closed in this chunk.
- The full `BIF_CFG_DEV1_RC0_*` address block continues beyond line 2467.
- The chunk ends mid-register at `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP`: line 2467 defines `MAX_TIME_SLOTS__SHIFT`, but the remaining shift/mask definitions for that register and subsequent VC/resource registers are outside this range.
- Any register address definitions, accessors, and call sites that consume these macros are outside this chunk.
