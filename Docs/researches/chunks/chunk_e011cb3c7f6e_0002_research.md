# Chunk Research: chunk_e011cb3c7f6e_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Line range: 2549-5020

## Scope

This chunk is a generated-style register offset header segment for AMD GC 11.5.0. It exposes preprocessor macros only: each hardware register has a `reg...` offset macro and a companion `reg..._BASE_IDX` macro. There are no functions, structs, runtime branches, or executable control flow in this range.

The visible API is the macro namespace consumed by register read/write helpers elsewhere in the AMDGPU driver. The chunk contains 17 visible address-block segments, with the first and last segments split by the requested chunk boundaries.

## API Surface

The chunk exports C preprocessor constants in this pattern:

- `#define regNAME 0xNNNN`: register offset value.
- `#define regNAME_BASE_IDX N`: register base-index selector, mostly `0` or `1`.

Visible address blocks and major register families:

- Lines 2549-2550: tail of the previous `gc_gcvml2pldec` block. Only `regGCUTCL2_PERFCOUNTER_RSLT_CNTL` and its base index are visible in this chunk.
- Lines 2553-2560: `gc_gcatcl2perfsdec`, base `0x37500`; ATC L2 perf counter select/mode registers.
- Lines 2563-2570: `gc_gcatcl2pfcntldec`, base `0x37510`; ATC L2 perf counter configuration and result control registers.
- Lines 2573-2584: `gc_gcl2tlbpldec`, base `0x37528`; GCL2 TLB perf counter config and result control registers.
- Lines 2587-2590: `gc_gcvmsharedhvdec`, base `0x3ea00`; `GCVM_PCIE_ATS_CNTL`.
- Lines 2593-2606: `gc_gcvml2pspdec`, base `0x3f900`; GCVM/GCU translation bypass, IOMMU enable/control, performance optimization, and translation-fault controls.
- Lines 2609-2612: `gc_gcl2tlbpspdec`, base `0x3f960`; GPUVA VMID translation assist control.
- Lines 2615-3060: `gc_shdec`, base `0xb000`; shader and compute register offsets. This includes SPI pixel/geometry shader program resources, shader checksums, shader user data and accumulators, compute program address/resources, compute dispatch state, restart/start coordinates, static thread management, destination enables, threadgroup IDs, perfcount enable, and reserved SH registers.
- Lines 3063-3524: `gc_cppdec`, base `0xc080`; graphics command processor registers. This includes PFP/ME program counters and interrupt state, ring-buffer base/read/write pointers, PQ/RB doorbell controls, timestamp registers, queue/MQD/HQD graphics state, CP DMA watch registers, CP pipe and ME pipe priority/status groups, ECC first-occurrence registers, busy/status registers, DDID bases, and CPC/CPG/CPF control subsets.
- Lines 3527-3562: `gc_spipdec`, base `0xc700`; SPI arbitration, workload pipe percentage registers for graphics/HP3D/CS0-CS7, per-VMID user accumulation/debug controls, and compute queue reset/context-save controls.
- Lines 3565-3704: `gc_cpphqddec`, base `0xc800`; CP HQD queue state for packet queues, EOP queues, IB state, atomic state, suspend/dequeue controls, MQD base/control, VMID, queue active/control, DDID, and HPD UTCL1 controls.
- Lines 3707-3732: `gc_tcpdec`, base `0xca80`; TCP watchpoint address/control registers for watchpoints 0-3.
- Lines 3735-3908: `gc_gdspdec`, base `0xcc00`; GDS per-VMID base/size for VMID0-15, GWS and OA per-VMID ownership, reset controls, compute max wave ID, context-switch status/counters for CS/PS/GS, and memory clean.
- Lines 3911-3954: `gc_rasdec`, base `0xce00`; RAS signature control, masks, and per-block signature registers for SX, DB, PA, SC, SPI, CB, and BCI.
- Lines 3957-5002: `gc_gfxdec0`, base `0x28000`; large graphics context register block. This includes DB depth/stencil/render state, TA/COHER base registers, PA scissor/viewport/window/clip state, VGT primitive/tessellation/streamout state, SPI PS input and scratch/user data related graphics state, SX blend/downconvert state, PA_SU/PA_CL rasterization state, PA_SC AA/VRS/conservative rasterization/binning state, and CB color target base/view/info/attrib/DCC registers for targets 0-7.
- Lines 5005-5014: `gc_pfvf_cpdec`, base `0x2a000`; PF/VF CP reserved registers plus `CP_MEC_CNTL` and `CP_ME_CNTL`.
- Lines 5017-5020: start of `gc_pfvf_grbmdec`, base `0x2a400`; only `GRBM_GFX_CNTL` and its base index are visible here.

## Control Flow

There is no local C control flow. The only ordering is declarative:

- Address-block comments group related macros.
- Register offsets within a block are mostly monotonic but not always contiguous.
- Consumer code will impose behavior by passing these constants into register access macros, packet emission logic, initialization tables, debug dumps, or perf/RAS handling.

The relevant "flow" risk is therefore data flow through macro expansion: incorrect offsets or base indices would redirect MMIO/register accesses in external users.

## State Represented

The chunk describes hardware-visible GPU state rather than driver-owned memory state:

- VM/translation state: ATS, IOMMU, translation bypass, translation-fault controls, and GPUVA/VMID assist.
- Performance/debug state: GC/ATC/TLB perf counters, SPI arbitration percentages, debug per-VMID controls, TCP watchpoints, RAS signatures.
- Shader/compute state: SPI shader program addresses/resources, user data, accumulators, checksums, compute dispatch and restart/start registers.
- Command processor state: CP rings, doorbells, queues, HQD/MQD state, timestamps, interrupts, pipe controls, ECC/status.
- GDS state: per-VMID GDS/GWS/OA partitioning and context-switch counters.
- Graphics pipeline state: DB/CB/PA/VGT/SPI/SX registers governing depth/stencil, render targets, scissors, viewports, primitive assembly, tessellation, binning, VRS, anti-aliasing, and color compression.
- PF/VF state: virtualization-facing CP and GRBM control registers at the chunk end.

## Dependencies

Visible dependencies are convention-based rather than explicit includes:

- Consumers depend on the `reg...` and `reg..._BASE_IDX` names being stable and matching the generated hardware register database.
- Bitfield definitions are not present here; users likely need companion `*_shift.h` / `*_mask.h` headers for field-level access.
- Register read/write helpers elsewhere in the driver must combine the offset and base index correctly. In this file, `_BASE_IDX` values change by address-block family: shader/CP/GDS/RAS blocks in this range commonly use base index `0`, while GCVM/perf, `gc_gfxdec0`, and PF/VF-visible blocks in this range use base index `1`.
- The address-block comments list byte-like base addresses, while the `reg...` values are register offsets used by the driver macro layer. Consumers must not assume the comment base address plus the macro value is a direct C expression in this header.

## Risks

- Chunk-boundary incompleteness: line 2549 is the tail of an earlier perf-counter block, and line 5020 is the start of `gc_pfvf_grbmdec`; cross-chunk readers need adjacent chunks for full block context.
- Macro-generation assumptions: every functional register needs a matching `_BASE_IDX` macro. Scripts that parse this file should treat paired lines as a unit.
- Sparse offsets: many blocks have holes in the offset sequence. Tools must preserve literal values and must not synthesize missing registers from numeric gaps.
- Names with repeated `BASE`: registers such as `regCB_COLOR0_BASE` produce companion names like `regCB_COLOR0_BASE_BASE_IDX`. Parsers must remove only the terminal `_BASE_IDX` suffix if deriving the register name.
- Base-index changes are semantically significant. Accidentally copying a macro into the wrong address-space family or normalizing all `_BASE_IDX` values would risk incorrect register access.
- The large `gc_gfxdec0` block mixes many pipeline units under one address block, so prefix-based ownership is broader than the block name suggests.

## Unresolved Cross-Chunk References

- The complete `gc_gcvml2pldec` block begins before line 2549. This chunk only sees the final `GCUTCL2_PERFCOUNTER_RSLT_CNTL` pair and cannot describe the full preceding perf-counter set without the previous chunk.
- `gc_pfvf_grbmdec` continues after line 5020. This chunk only sees `GRBM_GFX_CNTL`; adjacent following lines are required for the rest of the PF/VF GRBM block.
- Field semantics, masks, reset values, and legal programming sequences are outside this offset-only chunk and must be resolved from companion generated headers and the driver code that programs these registers.
- External users of these macros are not visible in this chunk, so exact call sites and initialization order remain cross-file research items.
