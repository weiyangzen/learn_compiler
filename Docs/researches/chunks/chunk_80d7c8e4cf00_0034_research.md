# Chunk Research: chunk_80d7c8e4cf00_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 80630-83051

## Scope

This chunk is a generated-style AMD NBIO 7.0 register bitfield header fragment. It exports preprocessor constants only: `*_SHIFT` values identify bit positions and `*_MASK` values identify the corresponding field masks. There are no functions, structs, enums, storage definitions, or executable control flow in this range.

The first line continues a register that began before this chunk: `PSP_EGRESS_POISON_STATUS_HI` masks for status bits 28-31 are visible at lines 80630-80665, while the start of the same register is outside the line range.

## APIs And Exports

The exported interface is the macro namespace consumed by AMDGPU/NBIO register access code. Callers are expected to combine these masks and shifts with MMIO/SMN register reads and writes defined elsewhere, typically using the matching address-offset header for the same ASIC block.

Major macro groups in this chunk:

- `PSP_*`: PSP poison, parity control/status, parity error status groups, threshold counters, and parity action controls.
- `NB_PCIE0DEVINDCFG*`, `NB_NBIF1DEVINDCFG*`, `NB_INTSBDEVINDCFG0`: IOHC bridge control/status, steering, and scratch fields for repeated device-indirect configuration blocks.
- `NB_PCIEDUMMY*`: PCI dummy device/vendor, status/command, class/revision, and header-type field definitions.
- `IOMMU_SMN_*`, `IOAPIC_MIO_*`, `NB_*RCBDG_INDCFG*`: index/data apertures for indirect SMN, IOAPIC, and root-complex bridge register access.
- `IOMMU_L2_1_*`: IOMMU L2 PCI/config capability fields, MSI fields, MMIO capability/write fields, stall controls, and SMMU ID registers.
- `L2_*` and `PPR_CONTROL`: IOMMU L2 indexed control/status fields for translation-walker, command processor, credits, error rules, clock/memory power gating, page size, and performance counters.

## Register Areas

`PSP` parity and poison fields dominate lines 80630-81716. The parity model is split into uncorrected (`UNCORR`), uncorrected-poison or UCP (`UCP`), and corrected (`CORR`) error-status groups 0-4. Each status group exposes bit-per-ID fields named `ParityErrDetected_Id0` through `ParityErrDetected_Id31`, with corresponding masks from `0x00000001L` through `0x80000000L`. Counter registers for UCP and corrected parity expose `ThresholdCounter` in bits 0-15 and `ResetEn` at bit 31. Four action-control registers expose `APML_ERR_En` for SERR, fatal, non-fatal, and corrected parity paths.

The device-indirect bridge blocks begin at line 81719 and repeat a common layout through line 82198. Each `*_IOHC_Bridge_CNTL` register defines disable and policy bits such as `BridgeDis`, `BusMasterDis`, `CfgDis`, `P2pDis`, `VDMDis`, `MaskUR_Enable`, posted-write/no-snoop controls, `IDOMode`, external-device CRS controls, `APIC_Enable`, and `APIC_Range`. Each instance also defines `MaskUR_Status`, `ForceSteering` plus an 8-bit `SteeringValue`, and two full-width scratch registers. Visible instances cover PCIE0 device-indirect config 0-6, NBIF1 device-indirect config 0-1, and INTSB device-indirect config 0.

PCI dummy config blocks at lines 82199-82250 define basic PCI configuration fields for two dummy endpoints: device/vendor IDs, command/status, revision and class code, header type, and writable header-type fields.

Indirect aperture blocks at lines 82251-82355 expose full-width index/data pairs. These include IOMMU SMN index/data 0-1, IOAPIC MIO index/data, PCIE0 root-complex bridge indirect config 0-6, and NBIF1 root-complex bridge indirect config 0-1. The macros only define the 32-bit payload fields; ordering and side effects of index-before-data accesses are handled by code outside this header.

IOMMU L2 config fields start at line 82356. The chunk defines PCI-style IOMMU identity and command/status fields, capability headers, base/range/misc capability fields, MSI capability/address/data/mapping fields, writable override registers ending in `_W`, DSFX/DSSX/DSCX dummy/control fields, DVM poison control, DMA/request stall controls, and SMMU ID registers. These fields describe reported IOMMU and SMMU capabilities such as translation support, MSI vectors, guest/physical/virtual address widths, feature flags, and architecture/implementation IDs.

The IOMMU L2 indexed register block begins at line 82798 and continues through the end of this chunk. It defines L2 status and sideband location fields, L2 controls, page-directory-cache controls, translation-walker controls, command-processor controls, guest-address masking, debug address fields, credit controls, error-rule disable registers, clock and memory power-gating controls, PPR interrupt coalescing fields, page-size controls, and performance counter event/count fields. The final visible line starts `L2_L2B_DVM_CTRL_0__DVM_INTGFX_REQID__SHIFT`; the rest of that register is in the next chunk.

## Control Flow

There is no runtime control flow. Compile-time behavior is limited to macro substitution by the C preprocessor. The implicit usage flow for consumers is:

1. Include this sh/mask header plus a companion offset/address header.
2. Read a hardware register via the ASIC register access layer.
3. Extract fields using `value & FIELD_MASK`, usually shifted by `FIELD__SHIFT`.
4. Compose writes by clearing `FIELD_MASK` and ORing shifted field values.

Indirect-register groups imply a hardware access sequence, but that sequence is not implemented here. Index/data pairs such as `IOMMU_SMN_INDEX_0` and `IOMMU_SMN_DATA_0` or `NB_PCIE0RCBDG_INDCFG*_RC_SMN_INDEX/DATA` require external code to write an index before reading/writing data.

## State

This header owns no mutable software state. The named fields correspond to hardware state in PSP, NBIO bridge, PCI dummy, IOAPIC, IOMMU L2, and IOMMU L2 indexed registers. State classes visible in this chunk include:

- Error state: PSP poison/parity status bits, IOMMU PCI status bits, DVM poison control, and L2 error-rule disable fields.
- Configuration state: bridge disable/policy fields, IOMMU command/capability/base/range fields, MSI/mapping fields, SMMU feature fields, and L2 control fields.
- Counters and thresholds: PSP parity threshold counters, L2 credit fields, PPR interrupt delays, L2 performance counter event selectors and count registers.
- Debug/test state: bridge scratch registers, PCI dummy fields, IOMMU dummy registers, L2 translation-walker debug fields, and BIST/header fields.
- Power/performance state: L2 clock gating, memory power-gating thresholds, page size, prefetch, cache, and credit controls.

## Dependencies

The chunk depends on the surrounding generated register-header convention: comments name register blocks, macro names encode register and field names, and numeric masks are hexadecimal constants with `L` suffixes. It is useful only with external definitions for actual register addresses and access helpers.

Likely consumers are AMDGPU NBIO, PSP, PCIe, and IOMMU code paths under the Linux DRM AMD driver tree. They depend on exact macro spelling and bit placement. No standard-library or kernel API is referenced directly in this chunk.

## Risks

The main risk is silent hardware misprogramming if any mask or shift diverges from the ASIC register specification. Because the macros are untyped constants, the compiler cannot validate field width, reserved-bit handling, read-only/write-only policy, or whether a field belongs to the selected register instance.

Repeated layouts create copy/paste or generation risks. Device-indirect bridge blocks are nearly identical across PCIE0, NBIF1, and INTSB instances, so an incorrect prefix or one wrong bit mask could compile cleanly but target the wrong hardware behavior. The parity group macros similarly repeat 32 IDs across several status classes.

Reserved-field macros are present for many IOMMU and L2 registers. Callers that write whole registers without preserving reserved bits may violate hardware requirements; this chunk does not encode access permissions or reset values.

Indirect apertures expose full-width index/data fields without ordering semantics. Consumers must know whether reads/writes require locking, posted-write flushing, polling, or index/data serialization; none of that is documented in this fragment.

The chunk starts and ends in the middle of logical register groups. `PSP_EGRESS_POISON_STATUS_HI` begins before line 80630, and `L2_L2B_DVM_CTRL_0` continues after line 83051, so any per-register validation must include adjacent chunks.

## Unresolved Cross-Chunk References

- Earlier chunks contain the beginning of `PSP_EGRESS_POISON_STATUS_HI` and likely related PSP poison status/control definitions needed to understand the full poison reporting model.
- Earlier chunks likely define address offsets for the same PSP parity, NBIO bridge, PCI dummy, IOMMU, and L2 registers, or the companion offset header does. This chunk only supplies masks and shifts.
- Later chunks contain the remainder of `L2_L2B_DVM_CTRL_0` and subsequent IOMMU L2 indexed registers.
- Consumer code outside this header determines whether these fields are read-only, write-one-to-clear, sticky status, lock-protected, or safe for read-modify-write operations.
