## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a partial view of an AMD GPU register bitfield mask header for GC 9.4.2. It contains only C preprocessor constants: `__SHIFT` and `_MASK` definitions used to encode/decode hardware register fields. No functions, structs, includes, or control flow are visible.

Purpose: define the hardware-visible bit layout for several GC address blocks. The chunk starts mid-register around `GCEA_ADDRDEC_MISC_CFG`, then covers GCEA address decode, normalization, IO arbitration/priority, performance counters, EDC/DSM error injection, clock gating, CAC/DIDT/EDC throttling, GDS status/protection/EDC, and GDS per-VMID aperture registers.

Important symbol groups:
- `GCEA_ADDRDEC*`: chip-select enable/base/mask/config/select fields for DRAM/GMI address decoding across instances `0`, `1`, and `2`, including secondary chip selects.
- `GCEA_IO_*`: read/write client-to-group maps, combine flush timers, group burst limits, priority aging/queue/fixed/urgency controls, urgency masks, and quantization thresholds.
- `GCEA_PERFCOUNTER*`: low/high counter values, counter configuration, and result-control trigger fields.
- `GCEA_EDC*` and `GCEA_DSM*`: error detection/correction counters and DSM/error-injection controls for DRAM, GMI, IO, page memories, tag memories, and MAM memories.
- `GCEA_CGTT_CLK_CTRL`: clock-gating timing and software override/stall override fields.
- `GC_CAC*`, `GC_DIDT*`, `GC_EDC*`, `GC_THROTTLE*`, `PCC_*`, `PWRBRK_*`: power, current activity counting, dI/dt, EDC, PCC, and throttling controls/counters.
- `GDS_*`: global data share configuration, busy/status bits, protection fault reporting, VM protection fault reporting, EDC counters, DSM controls, and VMID base/size/GWS/OA aperture fields.

Dependencies are purely preprocessor-level in this visible chunk. The macros are intended to be consumed by lower-level AMDGPU register programming code that writes MMIO registers using matching register address definitions from other headers. The file acts as hardware ABI documentation in source form: each constant encodes a specific bit position or mask that must match the ASIC register specification.

Integration role: this header provides the bitfield vocabulary for driver code, debug tooling, perf/EDC handling, power management, memory-address decoding, and GDS virtualization setup. Because these are raw register layouts, callers are expected to combine masks and shifts when constructing register values or extracting fields from hardware reads.

Risks:
- Any incorrect mask/shift silently programs the wrong hardware bits, which can affect memory routing, arbitration, throttling, fault handling, or error injection.
- The file is highly repetitive; manual edits are error-prone and should be treated as generated/register-spec data unless proven otherwise.
- This chunk begins and ends mid-file, so include guards, generation comments, neighboring register definitions, and complete `GDS_OA_VMID9` onward definitions are not visible.
- Fields ending in high bits, such as `0x80000000L`, depend on consumers using appropriate unsigned/register-width handling.

Study notes: read this as a register map, not algorithmic code. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, while `REGISTER__FIELD_MASK` gives the already-shifted mask. Repeated register families usually differ only by instance number, chip-select pair, VMID, or read/write direction.
