# Chunk Research: chunk_78c931a16bfc_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 83052-85538

## Scope

This chunk is a data-only slice of the generated AMD NBIO 7.0 shift/mask register-field header. It contains C preprocessor constants for hardware register bit positions and masks; it has no executable C code.

The range starts inside `L2_L2B_DVM_CTRL_0`: line 83051 contains `DVM_INTGFX_REQID__SHIFT` before the chunk, while this chunk contains the queue-id shift and both masks. It then covers L2B DVM/SDP/memory-power fields, L2B shadow bus-number fields, L2B PSP error-reporting fields, IOAPIC configuration and shadow remap fields, full IOMMU L1 PCIE0 and IOAGR control/shadow/PSP blocks, L2A control/shadow fields, and the beginning of SMMU MMIO identification. The range ends inside `SMMU_IDR0`; `SMMU_IDR0__RAS_MASK` and `SMMU_IDR1` start immediately after this chunk.

Within the requested range there are 2,070 `#define` directives, 391 comment/register markers, and 13 generated `addressBlock` markers. No structs, enums, functions, typedefs, include directives, or inline helpers are defined here.

## APIs And Data Defined

The public API is the generated macro namespace:

- `REGISTER__FIELD__SHIFT` gives a bit offset.
- `REGISTER__FIELD_MASK` gives the unshifted field mask.

Consumers include this file with the matching NBIO offset/default headers and use token-pasting register helpers or direct C preprocessor names to build masked MMIO/SMN read-modify-write operations.

Major visible register groups are:

- L2B IOMMU control continuation: `L2_L2B_DVM_CTRL_0`, `L2_L2B_DVM_CTRL_1`, `L2B_SDP_MAXCRED`, `L2B_SDP_PARITY_ERROR_EN`, `L2_ECO_CNTRL_1`, and `L2_L2B_MEMPWR_GATE_5` through `_10` define DVM request/queue IDs, invalidation page sizes, pending limits, SDP credits, parity enables, ECO bits, and memory-power maintain counters.
- L2B shadow and PSP blocks: `SHDW_PCIE0_Port*_NBIO_SUB_BUS_NUMBER_LATENCY` and `SHDW_NBIF1_Port*_NBIO_SUB_BUS_NUMBER_LATENCY` expose secondary/subordinate bus-number fields. `L2BPSP_*` defines PSP hardware-error reporting enable/status and first/second event-code capture.
- IOAPIC configuration: `FEATURES_ENABLE`, `IOAPIC_BR0_INTERRUPT_ROUTING` through `BR8`, serial IRQ status, scratch registers, clock-gating controls, SDP port control, performance counter controls/counts, and page-slave control define interrupt routing, feature mode, low-power clock gating, and performance observation fields.
- IOAPIC shadow remap: `IOAPICSHDW_NB_PROG_DEVICE_REMAP_PBr0` through `PBr8` map bridge-programmed device identifiers.
- IOMMU L1 PCIE0 and IOAGR blocks: both address blocks have parallel `L1_PERF_*`, `L1_CNTRL_0` through `_5`, bank selection/disable, WQ status, feature support/control, program-memory controls, clock controls, guest address controls, ATS response controls, DMA/host request stall controls, SDP credit controls, ECO control, and page-slave control fields.
- IOMMU L1 shadow blocks for PCIE0 and IOAGR: `SHDWL1_IOMMU_MMIO_*` groups define device-table base/size, MMIO control, MMIO exclusion base/limit, PASID/domain/device counter bank locks, counter source banks, PASID/domain/device match banks, and IOMMU capability bits.
- IOMMU L1 PSP blocks for PCIE0 and IOAGR: `L1PSP_ERR_REP_CNTRL`, `L1PSP_CPD_STATUS_*`, `L1PSP_CPD_REQADDR_*`, and `L1PSP_REQ_CNTRL` cover CPD error reporting, timeout/overflow status, captured request address, and request controls.
- L2A IOMMU block: `L2_PERF_*`, `L2_STATUS_0`, `L2_CONTROL_*`, DTC/ITC/PTC controls, credit/update-filter/error-rule controls, clock gating, page-size controls, memory-power gating, power-gate control, and ECO control define the shared L2A translation-cache and fabric-facing controls.
- L2A shadow block: `SHDWL2A_IOMMU_MMIO_*`, SMI filter registers, device-table sizes, IOMMU capability/control write mirrors, and MMIO control write-capability fields expose shadowed IOMMU MMIO configuration and advertised capabilities.
- SMMU MMIO block start: `SMMU_IDR0` defines feature-identification fields such as stage-1/stage-2 support, translation table format, coherent access, HTTU, ATS, PRI, VMID/ASID width, endianness, stall/termination models, stream-table level, and RAS shift. The final `RAS` mask is outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only flow implied by the data is the external register-access pattern:

1. Driver code selects the NBIO 7.0 register offset or SMN address from sibling generated headers.
2. A field value is shifted by the matching `__SHIFT` value and constrained by the matching `_MASK`.
3. Register helpers read, modify, write, poll, or decode hardware state using the resulting bit layout.

The visible field names imply external sequencing that is not encoded here: IOMMU enable and capability programming, DVM/TLB invalidation setup, L1/L2 cache control, page-table cache behavior, memory/clock/power-gating setup, IOAPIC routing, PSP error capture, and SMMU feature discovery must be ordered by driver code or firmware-facing logic outside this generated header.

## State And Data Effects

The macros are immutable compile-time constants. They do not read or write memory by themselves. When used by consumers, they affect or observe hardware state in these domains:

- IOMMU translation state: L1/L2 cache filtering, fragmentation behavior, cache hit policy, DTC/ITC/PTC way/hash controls, page-size support, guest-address mode, ATS response behavior, DVM invalidation sizing, and device-table/exclusion-window shadow configuration.
- Flow-control and queue state: L1/L2 credits, L2B SDP max credits, WQ status fields for IOAGR/PCIE0, pending DVM limits, and DMA/host request stall controls.
- Error and diagnostics state: parity-error enables, L1/L2 PSP error-reporting controls, captured CPD request addresses, hardware-error first/second event codes, error-rule controls, IOAPIC and IOMMU performance counters, and SMMU feature ID fields.
- Interrupt and routing state: IOAPIC feature enables, bridge interrupt route group/swizzle/map fields, serial IRQ status, and IOAPIC shadow device remaps.
- Power and clock state: IOAPIC glue clock-gating fields, L1 clock control, SDP clock request controls, L2A/L2B memory-power gate maintain counters, L2A power-gate controls, and L2A clock-gate controls.
- Capability/advisor state: L1/L2A shadow capability macros advertise IOMMU enable, architecture/DVM mode, IO-TLB/EFR support, prefetch/PPR/NX/GT/GA/PC/HATS/US/GAM support, PAS max, DTE segmentation, EPH support, and SMMU IDR0 features.

## Dependencies

- This file is generated and depends on the rest of `nbio_7_0_sh_mask.h` for a complete header guard and adjacent partial register groups.
- Matching address/default data lives in sibling NBIO 7.0 generated headers, especially `nbio_7_0_offset.h`, `nbio_7_0_smn.h`, and `nbio_7_0_default.h`. For example, `nbio_7_0_default.h` contains default-value symbols for representative registers in this chunk such as `smnL2_L2B_DVM_CTRL_0_DEFAULT`, `smnIOMMU_L1_PCIE0_L1_CNTRL_0_DEFAULT`, `smnSHDWL2A_IOMMU_MMIO_CNTRL_0_DEFAULT`, and `smnSMMU_IDR0_DEFAULT`.
- Similar NBIO revisions under the same directory, such as `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, `nbio_7_9_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h`, define neighboring hardware contracts. Consumers must include the correct ASIC-version header because same-looking field names can differ by generation.
- Exact sampled field macros from this chunk were found only in generated headers during a local search, not in normal C call sites. They may still be consumed indirectly through generated token-pasting helpers, tables, platform code outside the searched subset, or reserved for firmware/debug paths.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Incorrect shifts or masks can write the wrong hardware bits while still compiling cleanly.
- Macro spelling is part of the API. Token-pasting helpers rely on exact register and field names, including capitalization such as `Reserved`, `RESERVED`, `Ioapic_*`, and mixed-case field names.
- Reserved fields are explicitly represented in many registers. Consumers should avoid writing reserved masks except as part of documented reset/default values.
- Several blocks are duplicated with only an instance prefix change, especially `IOMMU_L1_PCIE0_*` versus `IOMMU_L1_IOAGR_*` and their shadow/PSP variants. Copy/paste mistakes can silently target the wrong IOMMU instance.
- Counter and match-bank macros are dense and repetitive. Bank, counter, high/low, PASID/domain/device, and valid/mask fields must remain paired with the correct register instance.
- Control and status fields coexist in the same chunk. Code must distinguish writable control bits from status, captured-address, feature-ID, and capability-reporting fields.
- Page-size, DVM invalidation, device-table, exclusion-window, and capability bits affect address translation correctness. Misprogramming them can cause translation faults, stale mappings, or access-permission bypass/denial.
- Power and clock-gating fields can affect register visibility and hardware readiness. They require external sequencing not documented by this header.

## Unresolved Cross-Chunk References

- The first complete register group is not fully contained: `L2_L2B_DVM_CTRL_0__DVM_INTGFX_REQID__SHIFT` is on line 83051, before the requested range.
- `SMMU_IDR0` is also incomplete: `SMMU_IDR0__RAS_MASK` is on line 85539, immediately after this range, and `SMMU_IDR1` begins at line 85540.
- Earlier chunks contain the preceding L2B performance-counter and DVM context; later chunks continue SMMU MMIO ID, queue, control, status, command, event, stream-table, and translation state if present in this generated header.
- The address selection mechanism for these fields is outside this chunk. Offset/SMN headers and runtime register-helper code are needed to map each field group to an actual MMIO or SMN access path.
- Runtime sequencing for IOMMU enablement, cache invalidation, IOAPIC routing, PSP error handling, power gating, and SMMU feature discovery is not visible in this generated field-definition slice.
