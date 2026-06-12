# Chunk Research: chunk_96aff36230d1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`
Line range: 5014-7492

## Scope

This chunk is a slice of the generated AMD GC 11.0.3 register-offset header. It is preprocessor data only: there are no functions, structs, enums, variables, branches, or executable statements. The visible API consists of `#define` constants for graphics-core MMIO register offsets and companion `*_BASE_IDX` constants used by AMDGPU register-address construction macros.

The range starts inside the `gc_gdspdec` address block, after the block comment and after earlier GDS VMID definitions. It ends inside the `gc_gfxudec` address block at `regVGT_TF_RING_SIZE`, before that register's `regVGT_TF_RING_SIZE_BASE_IDX` and before later user/config registers.

Within this exact range there are 2,407 `#define` lines: 1,204 register-offset macros and 1,203 `*_BASE_IDX` macros. The one-count mismatch is caused by the final boundary ending on an offset macro without its base-index partner.

## APIs And Data Defined

The exported names use this shape:

- `reg<REGISTER>`: register offset within the selected generated base segment.
- `reg<REGISTER>_BASE_IDX`: base-segment index for that offset. In this chunk, GDS/RAS use base index `0`; most later GC, PF/VF, PF-only, and GFX user/config registers use base index `1`.

Visible address blocks and line-local coverage:

- Lines 5014-5159 continue `gc_gdspdec` from the previous chunk. This slice covers `regGDS_VMID6_SIZE` through `regGDS_MEMORY_CLEAN`, including GDS VMID base/size entries, GWS VMID ownership registers, OA VMID ownership registers, reset controls, compute max wave id, CS/GFX/PS/GS context-switch status/counters, and memory clean.
- Lines 5162-5205 define `gc_rasdec` at base address `0xce00`. It exposes RAS signature control/mask and signature registers for SX, DB, PA, SC, SPI, CB, and BCI blocks.
- Lines 5208-5424 define `gc_gusdec` at base address `0x33000`. It covers GUS IO priority/urgency/queueing/combining knobs, command read/write and response FIFOs, credit/counter/status registers, BIF-side command/response FIFO controls, and read/write response FIFO controls.
- Lines 5428-6466 define `gc_gfxdec0` at base address `0x28000`. This is the largest complete block in the chunk and covers DB depth/stencil/render registers, PA/SC scissors/viewports/rasterization/sample locations, TA base address registers, coherency destination base registers, VGT/IA/GE primitive and index controls, SPI shader/user-data controls, SX controls, and CB color target registers for color targets 0-7.
- Lines 6470-6478 define `gc_pfvf_cpdec` at base address `0x2a000`, with PF/VF-visible config reserved registers plus `regCP_MEC_CNTL` and `regCP_ME_CNTL`.
- Lines 6482-6486 define `gc_pfvf_grbmdec` at base address `0x2a400`, with `regGRBM_GFX_CNTL` and `regGRBM_NOWHERE`.
- Lines 6490-6550 define `gc_pfvf_padec` at base address `0x2a500`, with variable-rate shading surface controls, PA/SC binner and AA sample-offset controls, mode controls, and VRS surface address/size registers.
- Lines 6554-6574 define `gc_pfvf_sqdec` at base address `0x2a780`, with SQ runtime/thread-trace/TMA address configuration.
- Lines 6578-6624 define `gc_pfonly_cpdec` at base address `0x2e000`, with PF-only CP debug, interrupt, aperture, queue, MES launch trace, DMA, and DFY command registers.
- Lines 6628-6634 define `gc_pfonly_cpphqddec` at base address `0x2e080`, exposing HPD/MES ROQ offsets and status.
- Lines 6638-6666 define `gc_pfonly_didtdec` at base address `0x2e400`, with DIDT index/data and auto-increment related controls.
- Lines 6670-6692 define `gc_pfonly_spidec` at base address `0x2e500`, with SPI command/debug/wavefront context-save status registers.
- Lines 6696-6706 define `gc_pfonly_tcpdec` at base address `0x2e680`, with TCP invalidate, status, debug, and credit registers.
- Lines 6710-6714 define `gc_pfonly_gdsdec` at base address `0x2e6c0`, with `regGDS_ENHANCE2` and `regGDS_OA_CGPG_RESTORE`.
- Lines 6718-6732 define `gc_pfonly_utcl1dec` at base address `0x2e600`, with UTCL1 controls and GCR/GCRD credit/debug registers.
- Lines 6736-6746 define `gc_pfonly_pmmdec` at base address `0x2e640`, with GCR general control and PMM controls/status.
- Lines 6750-7072 define `gc_pfonly_gccacdec` at base address `0x2eb40`, covering CAC aggregation, EDC, throttling, PCC/PWRBRK/DIDT stall patterns, performance counters, GC/SE CAC weights, CAC windows, and SE CAC indirect index/data registers.
- Lines 7076-7140 define `gc_pfonly2_spidec` at base address `0x2f000`, with SPI resource reservation and reservation-enable registers for CU indices 0-15.
- Lines 7144-7492 begin `gc_gfxudec` at base address `0x30000`. This slice includes CP EOP addresses/data, DMA addresses, fence and append data aliases, atomic preop registers, CP memory-controller access registers, semaphore/wait timeout registers, CP DMA ME/PFP controls, IB/ST/DB base and buffer-size registers, indirect draw/dispatch/index addresses, GDS backup addresses, coherency registers, RLC GPM perf counters, `regGRBM_GFX_INDEX`, and early VGT/GE draw setup registers through `regVGT_TF_RING_SIZE`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Emit an address-block comment and base address comment when a new hardware decoder window starts.
2. Emit each `reg...` offset macro.
3. Emit the immediately corresponding `reg..._BASE_IDX` macro.
4. Continue to the next register or address block.

Runtime control flow is external. AMDGPU code includes this offset header, the matching GC 11.0.3 shift/mask header, and base-address definitions, then uses token-pasting macros and MMIO helpers to form absolute addresses. These constants can affect runtime behavior indirectly because incorrect offsets or base indexes send register reads/writes to the wrong hardware location.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines compile-time constants that are later used to address hardware state.

Hardware state represented by this range includes:

- GDS VMID allocation, GWS/OA ownership, reset, context-switch accounting, and memory clean state.
- RAS signature collection/checking state for multiple graphics subblocks.
- GUS arbitration, priority, FIFO, credit, and response-tracking state.
- Core graphics pipeline state for depth/stencil buffers, color targets, scissor/viewports, rasterization, primitive assembly, shader/user-data inputs, and sample locations.
- SR-IOV-sensitive PF/VF and PF-only control state for CP, GRBM, PA, SQ, SPI, TCP, GDS, UTCL1, PMM, DIDT, CAC, EDC, and throttling.
- GFX user/config command-processor state including EOP writeback, command DMA, append/fence data, atomics, IB/ST/DB buffers, semaphores, coherency, indirect draw/dispatch addresses, and early draw geometry setup.

The `*_BASE_IDX` value is part of the effective address data. Duplicate numeric offsets are not necessarily aliases unless the base index and address-block context also match.

## Dependencies

- This header depends on the file-level include guard and generated naming convention outside the requested range.
- Consumers need AMDGPU GC register-address machinery, typically macros that combine `reg...` and `reg..._BASE_IDX` with generated base arrays or base-address tables.
- Field-level programming depends on the matching shift/mask header for this ASIC version, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`.
- Runtime users are outside this chunk in AMDGPU GC/GFX/CP/RLC/SOC initialization, ring, queue, interrupt, debug, power, RAS, and SR-IOV paths.
- The PF/VF and PF-only block split implies dependence on virtualization mode and privilege context. This chunk names which offsets exist in each generated window but does not define access policy or legal programming sequences.

## Risks And Invariants

- Register-map fidelity is the main invariant. Any changed numeric offset, base index, or macro name can compile cleanly while redirecting MMIO to unrelated hardware.
- Offset and base-index macros must remain paired. This range starts after the `regGDS_VMID6_BASE` pair and ends before `regVGT_TF_RING_SIZE_BASE_IDX`, so chunk-local pair validation must account for boundary incompleteness.
- Token-pasting consumers depend on exact spelling. Renaming suffixes, changing prefixes, or altering instance numbers breaks compile-time register-table generation.
- Repeated offsets require context. For example, GDS offsets around `0x20c0` overlap numerically with later CP/GFXU offsets, but they are in different address blocks/base contexts. Duplicate-value scanners must include base index and address block.
- Some same-offset names are intentional aliases inside the same block, such as `regCP_APPEND_DATA`/`regCP_APPEND_DATA_LO`, `regCP_APPEND_LAST_CS_FENCE`/`regCP_APPEND_LAST_CS_FENCE_LO`, `regCP_ATOMIC_PREOP_*`/`regCP_ME_ATOMIC_PREOP_*`, and GDS atomic ME aliases.
- PF-only registers should not be treated as generally accessible VF registers. The generated names distinguish PF/VF from PF-only windows, but enforcement is external.
- Many registers are debug, RAS, throttling, EDC, CAC, or reserved/control registers. This header does not encode read-only/write-only/self-clearing behavior, required delays, valid values, or side effects.
- Large repeated families invite mechanical mistakes: CB color target 0-7 blocks, viewport/scissor 0-15 blocks, CAC weight arrays, SPI CU reservation 0-15 arrays, and CP address low/high pairs must preserve sequence and pairing.

## Unresolved Cross-Chunk References

- Previous chunk: the `gc_gdspdec` address-block comment, base address `0xcc00`, and earlier GDS VMID definitions are before line 5014. This chunk begins at `regGDS_VMID6_SIZE`, so `regGDS_VMID6_BASE` and its base index are outside the requested range.
- Next chunk: `regVGT_TF_RING_SIZE_BASE_IDX` and the continuation of `gc_gfxudec` after line 7492 are outside this chunk. Later VGT/GE/PA user/config registers and the file epilogue must be covered elsewhere.
- Matching field masks/shifts are not visible here, so bit meanings and valid programming values cannot be derived from this chunk alone.
- Absolute MMIO addresses cannot be resolved from this file slice alone because the generated base-address arrays/macros are external.
- The hardware register database or generator that explains reserved gaps, aliases, PF-only placement, and block-specific access rules is not present in the chunk.
