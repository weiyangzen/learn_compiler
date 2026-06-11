## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`

Purpose: this chunk is a generated-style AMD GPU register offset header for GC 9.4.2. It defines preprocessor constants mapping symbolic register names to numeric indirect-register offsets.

Important symbols/configuration:
- `ixGC_CAC_*`: many clock/activity counter or compute activity counter related weights, accumulators, and override registers for GC blocks such as `CB`, `CP`, `DB`, `GDS`, `LDS`, `PA`, `SPI`, `SQ`, `TCC`, `TCP`, `TD`, `VGT`, `WD`, `CU`, `EA`, `RMI`, and `UTCL2_*`.
- `ixEDC_STALL_PATTERN_*`, `ixPCC_STALL_PATTERN_*`, `ixPWRBRK_STALL_PATTERN_*`: stall/throttle/power-break pattern registers.
- `ixFIXED_PATTERN_PERF_COUNTER_*`: fixed-pattern performance counter control/counter registers.
- Address block comments identify distinct indirect spaces:
  - `secacind`, base `0x0`, with `ixSE_CAC_CNTL`, `ixSE_CAC_OVR_SEL`, `ixSE_CAC_OVR_VAL`.
  - `sqind`, base `0x0`, with SQ wave debug/status/register state offsets.
- `ixSQ_WAVE_*`: shader queue wave inspection/debug registers, including status, trap status, hardware ID, allocation, PC, instruction words, TTMP registers, `M0`, and `EXEC`.
- Several `ixSQ_INTERRUPT_WORD_*` aliases all map to `0x20c0`, indicating multiple semantic names for the same underlying offset.

Dependencies: this header has no visible includes or functions in the chunk. Its consumers depend on C preprocessor macros and likely combine these offsets with AMDGPU register access helpers elsewhere. The visible file ends with `#endif`, so the include guard was opened outside this chunk.

Integration role: these constants provide the ABI-like register naming layer used by driver code to read/write GPU hardware registers without embedding raw offsets at call sites. Correctness matters because the values are hardware contract data for a specific ASIC generation.

Risks:
- This is a partial chunk; the opening guard, earlier offsets, and any generation metadata are not visible.
- The first visible token `0016` appears to be a chunk boundary artifact or tail of a previous macro line, so it should not be interpreted independently.
- Duplicate offset aliases, especially `ixSQ_INTERRUPT_WORD_*`, are intentional-looking but risky for automated tooling that assumes one symbol per address.
- Manual edits are high risk: a wrong hex value would silently target the wrong hardware register.

Study notes:
- Treat this file as register-map data, not logic.
- Group symbols by address block and prefix when navigating.
- For driver call-site research, search for specific macro names rather than broad prefixes like `ixGC_CAC`, which will likely be noisy.
