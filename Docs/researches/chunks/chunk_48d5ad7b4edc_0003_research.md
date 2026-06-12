# Chunk Research: chunk_48d5ad7b4edc_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`
Line range: 9121-11899

## Scope

This chunk is the tail of the AMD GMC 6.0 shift/mask register header. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or executable statements. The range ends with the header's closing `#endif` on line 11899.

The visible API surface is 2777 `#define` entries: 1388 `_MASK` constants and 1389 `__SHIFT` constants. The imbalance is caused by the chunk starting at the `__SHIFT` half of `MC_SEQ_TRAIN_WAKEUP_MASK__D0_DATA_FIFO_READY_WAKEUP`, whose `_MASK` half is on line 9120 outside this range.

## APIs And Data Defined

- The API is macro-only. Each register field is represented as `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`, with the mask already positioned in the target register.
- Register addresses are not defined here. The matching address API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_d.h`, with examples such as `mmMC_SEQ_TRAIN_WAKEUP_MASK`, `mmMC_XPB_CLG_CFG0`, `mmVM_L2_CNTL`, `mmVM_L2_CNTL2`, and `mmVM_L2_CNTL3`.
- Early definitions cover memory-controller sequencer training and framing fields: wakeup masks, TSM counters/control/debug indices, TX framing for DQ/DBI/EDC/FCK across D0/D1, vendor IDs, WCDR controls, and write-control delay fields.
- Shared memory-channel and training status definitions include channel map/remap, blackout control, EDCCDR training registers, EDC status, PRBS error counters, and TSM debug counter/state registers.
- Memory VM and client-side fields include AGP aperture bounds, display-controller write hit regions, frame-buffer location/offset, L1 TLB debug/status for MB/MD/MX clients, L2 arbiter credits, and system aperture/default address registers.
- Memory-controller write arbitration fields cover client groups such as CB, DB, GFX, LCL, OTH, SYS, HUB, TC0, and TC1. These define priority, urgent, stall, and request/return behavior masks.
- Crossbar fields cover address decoding, arbitration, tri-remap, performance monitor controls/results, read/write request and return credits, remote/two-channel controls, and spare registers.
- XPB fields are the largest family in this chunk. They define CLG entries, clock gating, interface config/status, loopback address, miscellaneous configuration, P2P BARs, peer system BARs, performance knobs, pipe status, router destination/source apertures, sticky status, sub-control, uncorrectable thresholds, WCB config/status, and XDMA peer/router equivalents.
- MPLL fields expose memory PLL control/status: analog-digital function control, DQ status, functional controls, sequencer microcode words, spread-spectrum controls, and timing registers.
- Final VM fields cover context 0/1 controls and fault handling, page-table base/start/end/default/fault addresses, page-table base addresses for contexts 2-15, context disable bits, dummy-page fault controls, invalidation request/response domains, VM L2 cache controls, identity apertures, PRT apertures, and PRT fault-disable/store-invalid-entry controls.

## Control Flow

There is no direct software control flow in this chunk. Runtime behavior is created by consumers that include this header, combine these masks/shifts with register offsets, and perform MMIO reads, writes, polls, or read-modify-write operations.

The implied hardware control paths are visible in the register names:

- Sequencer and training macros configure or observe wakeup causes, TSM state, WCDR/PRBS operation, write delays, EDC status, and PRBS error counts.
- VM macros configure address translation, page-table context enablement, protection-fault reporting/defaulting, dummy-page behavior, invalidate request/response handshakes, L2 cache behavior, and PRT handling.
- Crossbar and XPB macros configure routing, BAR mapping, credit limits, arbitration, peer-to-peer apertures, XDMA peer routes, flush behavior, and sticky/status reporting.
- MPLL macros configure or observe PLL enable/reset, spread spectrum, function controls, DQ status, and sequencer microcode values.

## State And Data Effects

- The chunk itself has no C state and causes no runtime side effects; it only defines symbols for compilation.
- The macros describe mutable hardware state in GMC 6.0. Writes through these fields can affect memory training, DRAM write timing, memory-controller arbitration, crossbar routing, peer-to-peer BAR apertures, VM translation, VM fault handling, TLB/L2 invalidation, and memory PLL behavior.
- Status-like fields include TSM `DONE`/`ERR`, EDC status, PRBS error fields, TLB debug/status fields, XPB interface/pipe/WCB/sticky status, VM fault status, VM invalidate response, VM L2 busy state, and MPLL status fields.
- Many fields are repeated per instance or per context: D0/D1 memory channels, byte lanes, contexts 0-15, invalidation domains 0-15, CLG entries 0-36, P2P BARs 0-7, peer system BARs 0-9, router destination maps, and XDMA route maps. Correct interpretation depends on preserving the suffix-to-register mapping.

## Dependencies

- `gmc_6_0_d.h` supplies the register offsets that pair with these field masks. This header alone cannot address hardware registers.
- AMDGPU register access helpers outside this header perform the actual MMIO operations. Visible direct include users include `amdgpu/gmc_v6_0.c`, `amdgpu/si.c`, `amdgpu/gfx_v6_0.c`, `dce_v6_0.c`, `display/dc/resource/dce60/dce60_resource.c`, and `pm/legacy-dpm/si_dpm.c`.
- The file depends on the include guard opened before this chunk; only the closing `#endif` is visible here.
- Cross-version GMC headers (`gmc_7_0_sh_mask.h`, `gmc_7_1_sh_mask.h`, `gmc_8_1_sh_mask.h`, `gmc_8_2_sh_mask.h`) contain similar macro families but are not interchangeable. Field presence and bit layout can differ by ASIC generation.
- Hardware semantics, valid enumerated values, reset values, read/write permissions, and side effects are not encoded in this macro-only file.

## Risks And Invariants

- Boundary risk: line 9121 is only the shift definition for `MC_SEQ_TRAIN_WAKEUP_MASK__D0_DATA_FIFO_READY_WAKEUP`; its mask is outside this chunk on line 9120.
- End-of-file risk: line 11899 closes the include guard. Any generated merge or extraction must preserve that this chunk is the file tail, not a standalone header body.
- Mask/shift correctness is critical. A typo compiles normally but can program the wrong hardware bits during memory setup, VM setup, PLL setup, or invalidation.
- Repeated register families are copy/paste sensitive. Context numbers, channel suffixes, CLG indices, BAR indices, and invalidate domain numbers must not be normalized or reordered by downstream tooling.
- Reserved and debug-like fields are exposed as ordinary masks. Consumers should preserve unrelated bits during read-modify-write operations and avoid writing reserved/debug fields unless required by an ASIC-specific sequence.
- VM and XPB fields affect address translation and routing. Incorrect values can cause GPU page faults, stale translations, invalid peer apertures, or misrouted memory transactions.
- PLL and memory-training fields are timing-sensitive. Incorrect writes can destabilize memory clocks or training sequences.
- Some field names contain repeated words such as `*_MASK_MASK`; this is part of the generated naming contract and should not be "cleaned up" by hand.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `MC_SEQ_TRAIN_WAKEUP_MASK`, including `ALLOWSTOP*`, `D0_ARF_WAKEUP`, `D0_CMD_FIFO_READY_WAKEUP`, and the missing `D0_DATA_FIFO_READY_WAKEUP_MASK` definition.
- Whole-file context before this chunk contains the file prologue, include guard opening, generation context if any, and earlier GMC register field families.
- Companion offset context in `gmc_6_0_d.h` is required to map these field names to actual MMIO addresses.
- Runtime consumers outside this header determine which fields are read-only, write-only, self-clearing, preserved, or sequenced with waits/polls.
