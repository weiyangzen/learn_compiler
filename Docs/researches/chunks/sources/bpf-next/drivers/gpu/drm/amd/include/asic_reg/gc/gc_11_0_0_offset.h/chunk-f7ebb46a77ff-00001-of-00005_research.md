## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for the GC 11.0.0 graphics IP block. It contains preprocessor `#define`s mapping symbolic register names to MMIO register offsets, plus companion `*_BASE_IDX` values that identify the register base aperture/index used by AMDGPU register access helpers.

Important visible structure:

- Header guard: `_gc_11_0_0_OFFSET_HEADER`.
- License: MIT-style AMD copyright header.
- Main content is organized by `// addressBlock` comments with hardware base addresses.
- Defines are pure constants; there are no functions, structs, enums, or includes in this chunk.

Major address blocks visible:

- `gc_sdma0_sdma0dec`, base `0x4980`: SDMA0 core decode registers.
- `gc_sdma0_sdma1dec`, base `0x6180`: SDMA1 core decode registers.
- `gc_sdma0_sdma0hypdec` / `sdma1hypdec`: SDMA microcode/self-load/F32 control registers using `BASE_IDX 1`.
- SDMA perf blocks: `sdma0perfsdec`, `sdma1perfsdec`, `sdma0perfddec`, `sdma1perfddec`.
- Graphics core blocks: `gc_grbmdec`, `gc_cpdec`, `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, `gc_gceadec`.

Important symbols and patterns:

- SDMA queue register families repeat for queues `0..7` on both SDMA0 and SDMA1:
  - Ring buffer control/base/read/write pointers: `QUEUE*_RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, high halves.
  - IB state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO/HI`, `IB_SIZE`.
  - Doorbells and scheduling: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `SCHEDULE_CNTL`.
  - Preemption/mid-command state: `PREEMPT`, `RB_PREEMPT`, `MIDCMD_DATA0..10`, `MIDCMD_CNTL`.
- SDMA1 offsets mirror SDMA0 offsets with a visible `0x0600` offset delta for the main decode block.
- `regCP_RB0_RPTR` and `regCP_RB_RPTR` are aliases to the same offset `0x0f60`.
- `BASE_IDX` is `0` for most ordinary GC/SDMA decode registers and `1` for higher-address hypervisor/perf counter decode windows in this chunk.

Dependencies and integration role:

- This file is consumed by AMDGPU driver code that needs stable symbolic names for hardware register access.
- It likely pairs with matching mask/shift headers for bitfield interpretation, but this chunk only provides offsets.
- Register access code can combine `regFOO` and `regFOO_BASE_IDX` with AMDGPU macros/functions to read/write the correct MMIO aperture.
- The constants are ABI/binary-tooling relevant because incorrect offsets can cause MMIO writes to the wrong hardware registers.

Risks:

- Manual edits are high risk; these values should stay synchronized with AMD hardware register database generation.
- The repeated SDMA queue patterns make copy/paste errors easy to miss.
- Alias symbols such as `regCP_RB_RPTR` may be intentional compatibility names; removing or changing them could break existing call sites.
- The chunk ends mid-define at `regGCEA_IO_WR_COMBINE_FLUSH_BASE_IDX`, so the visible file is incomplete and no conclusion should be drawn about final header closure or later address blocks.

Study notes:

- Treat this as a register map, not behavioral code.
- Learn the naming convention first: `reg<block>_<register>` plus `reg<block>_<register>_BASE_IDX`.
- For SDMA, compare queue blocks by offset stride to understand how driver code may index queues.
- For debugging register reads/writes, verify both the symbolic offset and its `BASE_IDX`; the numeric offset alone is not always enough.
