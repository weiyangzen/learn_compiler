# Chunk Research: chunk_e8d1a81f639b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`  
Line range: 1-2486

## Scope

This chunk is the opening slice of the generated AMD GC 11.0.3 register offset header. It contains the MIT-style AMD copyright/license block, opens the `_gc_11_0_3_OFFSET_HEADER` include guard, and then exports C preprocessor constants for MMIO register offsets and their companion base-index selectors.

The range covers complete SDMA0 and SDMA1 public decoder blocks, SDMA hypervisor/performance blocks, GRBM and CP front-end status/control offsets, PA/SQ/SPI/texture/GDS blocks, and the beginning of the render-backend DB block. The range ends inside `gc_rbdec` at `regDB_DEBUG5`, so the render-backend block continues in the next chunk.

## APIs And Exports

The exported API surface is macro-only:

- `reg<NAME>` macros map symbolic GC 11.0.3 register names to generated register offsets.
- `reg<NAME>_BASE_IDX` macros select the register base aperture used by AMDGPU register helpers.
- `// addressBlock:` and `// base address:` comments group generated ranges but do not create C symbols.

Address blocks visible in this chunk:

- Lines 28-885: `gc_sdma0_sdma0dec`, base comment `0x4980`, exports SDMA0 core registers and queues 0-7. Offsets run from `regSDMA0_DEC_START` at `0x0000` through `regSDMA0_QUEUE7_MIDCMD_CNTL` at `0x0333`; visible base indices are `0`.
- Lines 886-1743: `gc_sdma0_sdma1dec`, base comment `0x6180`, mirrors the SDMA0 core/queue layout for SDMA1. Offsets run from `regSDMA1_DEC_START` at `0x0600` through `regSDMA1_QUEUE7_MIDCMD_CNTL` at `0x0933`; visible base indices are `0`.
- Lines 1744-1785 and 1786-1827: `gc_sdma0_sdma0hypdec` and `gc_sdma0_sdma1hypdec`, base comments `0x3e200` and `0x3e280`, export SDMA microcode, VM context, virtualization reset, context/public register type, VM control, and F32 control offsets. These use base index `1`.
- Lines 1828-1847 and 1848-1867: SDMA0/SDMA1 performance-selection blocks, exporting counter config, result control, misc control, and counter select offsets. These use base index `1`.
- Lines 1868-1883 and 1884-1899: SDMA0/SDMA1 performance-data blocks, exporting low/high counter result offsets. These use base index `1`.
- Lines 1900-1985: `gc_grbmdec`, base comment `0x8000`, exports GRBM control/status, soft reset, clock enable, read/write error, trap, UTCL2 invalidation, fence range, scratch registers, and async VF violation-data offsets. Base index is `0`.
- Lines 1986-2107: `gc_cpdec`, base comment `0x8200`, exports command processor debug/status, busy/stall counters, header dumps, ring read/write pointer status, ROQ/STQ/MEQ thresholds and availability, command index/data, interrupt debug, and privilege violation offsets. Base index is `0`.
- Lines 2108-2171: `gc_padec`, base comment `0x8800`, exports VGT, IA/WD UTCL1, GE, CC_GC, PA_CL, and PA_SU/SC FIFO/control offsets. Base index is `0`.
- Lines 2172-2241: `gc_sqdec`, base comment `0x8c00`, exports SQ/SQC/LDS/SP config, arbitration, debug/trap/watch registers, indirect index/data, command, and SQC misc config offsets. Base index is `0`.
- Lines 2242-2385: `gc_shsdec`, base comment `0x9000`, exports SX/SPI debug, SPI config, wave-lifetime limit/status, load-balancer, export/scoreboard buffer, CSQ active count, BCI/SPIS debug, and trap-screen offsets. Base index is `0`.
- Lines 2386-2413: `gc_tpdec`, base comment `0x9400`, exports TD and TA control/status/scratch offsets. Base index is `0`.
- Lines 2414-2441: `gc_gdsdec`, base comment `0x9700`, exports GDS config/status/protection-fault, EDC, and DSM control offsets. Base index is `0`.
- Lines 2442-2486: start of `gc_rbdec`, base comment `0x9800`, exports initial DB debug, stutter-control, credit/watermark, subtile/cacheline/FIFO, burst, ring, memory-arb, and exception-control offsets. This block is incomplete in this chunk.

## Control Flow

There is no executable control flow. The file is declarative generated C preprocessor data:

1. The include guard is opened.
2. Address-block comments identify the hardware register decoder and nominal base address.
3. Offset macros are emitted in hardware-register order, with gaps for unlisted registers.
4. Each offset macro is paired immediately with a `_BASE_IDX` macro.

Runtime behavior belongs to code that includes this header. AMDGPU GC/SDMA/GFX code passes these offsets and base indices to register access helpers; field encoding, access ordering, side effects, and privilege constraints are not represented here.

## State Model

The macros describe hardware-visible register locations, not software-owned state.

The SDMA decoder blocks model two SDMA engines. Each engine exposes global state for timestamps, power/control, GB address config, status, watchdog, EDC, atomics, UTCL1/XNACK/TLBI, ordering, error logs, scratch RAM, queue reset, firmware status, and AQL/IOV-related status. Each engine also exposes eight repeated queue register sets containing ring buffer base/read/write pointers, read-pointer writeback addresses, IB control/base/size/offset, skip/context status, doorbell/log/offset, CSA address, scheduling/preemption, write-pointer polling, AQL control, minor pointer update, RB preempt, and mid-command data/control registers.

The SDMA hypervisor blocks expose per-engine firmware and virtualization state: microcode address/data/selfload, broadcast microcode access, VM context ranges/control, active function ID, virtual reset requests, register type classification, VM control, and F32 control.

The SDMA performance blocks separate selector/config state from result state. `perfsdec` contains counter configuration and event-selection registers; `perfddec` contains low/high result registers for aggregate and per-counter values.

The GRBM and CP blocks expose top-level graphics front-end state. GRBM covers global busy/status, soft reset, clocking, trap/error handling, invalidation range, fence ranges, scratch registers, and VF violation reporting. CP covers CPC/CPF/ME/PFP/MEC status, stalls, header dumps, ring pointer state, queue/resource availability, command index/data windows, interrupts, and privilege violation reporting.

The PA, SQ, SHS, TP, and GDS blocks expose geometry, shader, texture, and data-share state locations: VGT/GE/PA/WD/IA controls, shader core and LDS/SQC configs, watch/debug/indirect SQ windows, SPI/SX debug and wave-lifetime controls, texture pipe controls, and GDS protection/EDC/DSM registers.

The visible RB block starts depth-buffer/render-backend state with DB debug registers, stutter/clocking-related controls, credit/watermark and FIFO depths, memory arbitration, ring controls, and exception control. Additional RB state is outside the requested range.

## Dependencies

This chunk has no `#include` directives. Its practical dependencies are external:

- Consumers must include this generated header for GC 11.0.3-specific symbolic register offsets.
- Matching GC 11.0.3 shift/mask headers are required for bitfield positions, masks, and value interpretation.
- AMDGPU register access helpers define how `reg...` offsets combine with `_BASE_IDX` values. In this range, SDMA public blocks use base index `0`, SDMA hypervisor/performance blocks use base index `1`, and the first graphics front-end blocks use base index `0`.
- Hardware register metadata is the source of truth for address-block grouping, base comments, offset values, and absent gaps.
- Neighboring chunks in this same file contain later GC blocks and the include-guard close.

## Risks And Fragility

- This is generated hardware metadata. Manual edits to offsets or base indices would be high risk and likely overwritten by regeneration.
- The SDMA0 and SDMA1 blocks are near-duplicates with a fixed offset shift. Copy/paste consumers can silently select the wrong engine or queue because the macro names differ only by engine and queue number.
- Queue register groups are repetitive but not expressed through arrays or formulas. Code that derives queue offsets arithmetically must match the generated layout, including gaps such as doorbell log/offset and mid-command ranges.
- Base address comments are descriptive. Driver code should use the generated `reg...` and `_BASE_IDX` symbols expected by the AMD register framework rather than recomputing addresses from comments.
- Offsets alone do not encode read/write permissions, clear-on-read/write-one-to-clear semantics, indexed-register protocols, privilege level, reset values, or required delays.
- Several visible registers are control or indirect access windows, such as `regSQ_IND_INDEX`/`regSQ_IND_DATA` and `regCP_CMD_INDEX`/`regCP_CMD_DATA`; incorrect access sequencing is a consumer-side risk not detectable from this header.
- The chunk boundary falls inside `gc_rbdec`. A per-file summary must merge this partial DB/RB state with the continuation after line 2486.

## Unresolved Cross-Chunk References

- Next chunk: continuation of `gc_rbdec` begins immediately after line 2486 with `regDB_DEBUG5_BASE_IDX` and additional DB/RB offsets.
- Next chunks: later GC address blocks, any indirect address blocks, and the closing `#endif` are outside this range.
- Companion files: field masks and shifts for all visible registers must be resolved in the matching GC 11.0.3 `*_sh_mask.h` headers.
- External driver code: call sites that consume `regSDMA*`, `regGRBM_*`, `regCP_*`, `regSQ_*`, `regSPI_*`, `regGDS_*`, and `regDB_*` macros are not visible here.
- Hardware documentation: reset values, access permissions, timing constraints, side effects, and detailed meanings for SDMA queues, GRBM/CP status, SQ/SPI debug windows, GDS protection, and DB controls are not represented by offset macros.
