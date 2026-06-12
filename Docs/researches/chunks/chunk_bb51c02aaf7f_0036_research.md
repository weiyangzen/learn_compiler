# Chunk Research: chunk_bb51c02aaf7f_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 85539-88106

## Scope

This chunk is a middle slice of the generated NBIO 7.0 register shift/mask header. It is data-only C preprocessor content: 2,059 visible `#define` constants, all following the generated field macro convention `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`. There are no C functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range.

The range starts at the final visible mask for `SMMU_IDR0` (`SMMU_IDR0__RAS_MASK`) and then covers the rest of the visible SMMU MMIO register field definitions through `SMMU_STRTAB_BASE_CFG`. It continues through six address blocks:

- `nbio_iohub_nb_ioagrcfg_ioagr_cfgdec`
- `nbio_sst0_sst_core_sstcorecfg`
- `nbio_sst1_sst_core_sstcorecfg`
- `nbio_iohub_iommu_l2mmio_l2mmiocfg`
- `nbio_iohub_nb_nbcfg_nb_cfgdec`
- `nbio_iohub_iommu_l2_iommul2cfg`

The chunk ends inside `IOMMU_L2_2_IOMMU_STATUS`: the shift definitions and first seven masks are visible, while the final three status masks and subsequent L2 PCI configuration fields are outside the requested range.

## APIs And Data Defined

The public API surface is a generated set of preprocessor constants used by AMDGPU/NBIO register access code. Each `__SHIFT` macro gives the bit offset of a field inside a register, and each `_MASK` macro gives the corresponding bit mask. The chunk contains 1,031 `__SHIFT` definitions and 1,028 `_MASK` definitions; the imbalance is caused by the requested line boundaries cutting across complete register definitions.

Major visible register families:

- SMMU capability/control fields: `SMMU_IDR1` through `SMMU_IDR5`, `SMMU_IIDR`, `SMMU_AIDR`, `SMMU_CR0`, `SMMU_CR0ACK`, `SMMU_CR2`, `SMMU_GBPA`, and stream-table base/config registers. Fields describe SMMU features such as SID/SSID sizing, queue sizing, supported page granularities, output address size, MSI/ATS/PRI/VATOS-related capabilities, enable/acknowledge state, abort/update control, and stream-table base address layout.
- IOAGR configuration fields: `IOAGR_GLUE_CG_LCLK_CTRL_*`, request/response decode overrides, user-bit bypass, SDP port control, performance counter controls/counts, program master/slave controls, SION scheduling registers, pool credit allocation registers, and livelock watchdog threshold.
- SST core 0 and SST core 1 fields: duplicated `SST_CORE0_*` and `SST_CORE1_*` definitions for clock controls, enable controls, RSMU HCID/SIID fields, statistic fields, SION burst target/timeslot fields, wrapper clock-gating override fields, credit allocation fields, and backdoor registers.
- IOMMU L2 MMIO fields: device table, command, event, PPR, GA, and alternate buffer base registers; IOMMU control and status registers; extended feature registers; exclusion ranges; SMI filter registers; MARC base/relocation/length windows; head/tail pointers; overflow/autoresponse controls; MSI capability/address/data/mapping capability fields; DSFX/DSCX/DSSX; counter configuration; counter bank fields; PASID/domain/device match fields; and counter report fields.
- NB PCI/config fields: `NB_NBCFG2_NB_*` definitions for vendor/device/class IDs, command/status, revision, header, adapter/subsystem IDs, PCI control, SMN index/data windows, scratch registers, PCI arbitration, DRAM slot/top-of-DRAM fields, index/data mutex locks, and NB performance counter control.
- Beginning of IOMMU L2 PCI config fields: `IOMMU_L2_2_IOMMU_VENDOR_ID`, `IOMMU_L2_2_IOMMU_DEVICE_ID`, `IOMMU_L2_2_IOMMU_COMMAND`, and the partial `IOMMU_L2_2_IOMMU_STATUS` definition.

The largest groups by prefix in this range are `IOMMU_MMIO_*` (1,026 macros), `IOAGR_*` (374 macros), `NB_NBCFG2_*` (142 macros), `SST_CORE0_*` and `SST_CORE1_*` (112 each), `IOMMU_MARC_*` (112), `SMMU_*` (99), `IOMMU_L2_2_*` (42), and `SMI_FILTER_*` (40).

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow indirectly when included C code uses register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, or `SOC15_REG_FIELD`-style token-pasting macros.

The usual consuming flow is:

1. A C file includes `nbio_7_0_offset.h` and this matching `nbio_7_0_sh_mask.h`.
2. The caller reads a 32-bit register value through an AMDGPU MMIO, PCIE, SMN, or SOC15 helper.
3. A field helper pastes the register and field tokens into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
4. The helper masks, shifts, updates, or extracts the field value.
5. The caller writes the updated register value back where needed.

The chunk therefore provides bitfield contracts for later register programming but does not itself branch, loop, allocate, synchronize, read, or write.

## State And Data Effects

The header has no mutable state. Its constants describe hardware state layout for NBIO, IOAGR, SST, SMMU, and IOMMU registers.

State affected by consumers can include:

- SMMU feature discovery and enable/acknowledge state.
- IOAGR clock gating, soft clock overrides, request/response decode behavior, SION scheduling, pool credits, performance counters, and livelock monitoring.
- SST core clocking, enable state, RSMU identifiers, statistics, SION wrapper controls, and credit allocation.
- IOMMU device-table, command, event, PPR, GA, and alternate queue base addresses; control bits; status bits; MSI programming; exclusion/MARC address windows; head/tail pointers; overflow thresholds; and performance counters.
- NB PCI config-space-visible command/status/class/header/subsystem state, SMN indirect index/data windows, DRAM slot registers, mutex lock bits, and NB performance control.

Most fields are simple bit slices, but some represent high-risk control state: enable bits (`IOMMU_EN`, queue enables, PCI command enables), interrupt bits, MSI address/data fields, address base/limit fields split across low/high registers, lock/unlock bits, and error/status bits.

## Dependencies

- Direct include sites found in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`, supplies register offsets for the same symbolic register names. This chunk supplies field masks/shifts only.
- The matching default and SMN headers, `nbio_7_0_default.h` and `nbio_7_0_smn.h`, provide reset/default values and SMN index constants used alongside these masks.
- AMDGPU helper macros in `amdgpu.h`, `soc15.h`, and `soc15_common.h` depend on exact generated names such as `reg__field_MASK`, `reg__field__SHIFT`, and `reg##_BASE_IDX`.
- The IOMMU-related field definitions also depend semantically on the AMD IOMMU hardware register contract; this header does not encode access ordering, write-one-to-clear behavior, queue ownership, or synchronization rules.

## Risks And Invariants

- Exact macro names are part of the API. Renaming a register, changing field case such as `INT_Status`, or changing the double-underscore convention can break token-pasting consumers at compile time.
- Numeric values must match the ASIC register specification exactly. A wrong mask or shift can silently corrupt unrelated bits in MMIO registers, which is especially risky for IOMMU enable/control, MSI, queue base, status, and address-window fields.
- Low/high register pairs must be programmed consistently by consumers. This chunk contains many split base/limit/head/tail/counter definitions with `_0` and `_1`, `_LO` and `_HI`, or `Lower` and `Upper` suffixes.
- Duplicated core instances (`SST_CORE0_*` and `SST_CORE1_*`) have intentionally parallel field layouts. Copy or generation drift between instances could compile but program only one SST core correctly.
- Repeated IOMMU counter-bank groups encode a regular bank/counter/source/match/report pattern. Consumers or validation scripts must preserve bank and counter indices; a single swapped suffix can route a performance counter to the wrong selector or report field.
- Reserved fields are explicitly defined in several registers. Consumers should avoid treating named reserved masks as ordinary writable feature bits unless the hardware specification requires it.
- The chunk boundaries are not complete register boundaries. `SMMU_IDR0__RAS_MASK` belongs to a register whose shifts and earlier masks are in the previous chunk, and `IOMMU_L2_2_IOMMU_STATUS` is missing three masks that appear after line 88106.
- Because this is generated hardware metadata, manual edits are high risk and should be validated against the register database or regenerated source, not only against C compilation.

## Unresolved Cross-Chunk References

- The preceding chunk contains the `SMMU_IDR0` comment, all `SMMU_IDR0__*__SHIFT` definitions, and the earlier `SMMU_IDR0` masks that pair with the `SMMU_IDR0__RAS_MASK` line at this chunk's start.
- The following chunk contains the remaining `IOMMU_L2_2_IOMMU_STATUS` masks for received target abort, received master abort, signaled system error, and parity error detected, then continues into `IOMMU_L2_2_IOMMU_REVISION_ID` and later L2 PCI config fields.
- Register offsets for every visible register are outside this chunk in `nbio_7_0_offset.h`; absolute MMIO addresses cannot be resolved from this chunk alone.
- Runtime users that actually program SMMU/IOMMU queues, MSI, MARC windows, NB config, IOAGR scheduling, and SST controls are outside this generated header. This range only reveals the bit layout they must use.
- Access semantics such as read-only capability fields, write-one-to-clear status bits, required queue disable/flush ordering, and reserved-bit preservation are not encoded in these macros and require the hardware specification or consuming driver code.
