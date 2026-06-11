## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for MMHUB 1.7. It defines `#define` constants for register field shifts and masks, mainly for MMEA5 memory/interface arbitration, address normalization/decoding, priority, performance counters, and EDC/DSM diagnostic controls. There is no executable logic here; the file is consumed by driver code that constructs or decodes MMIO register values.

Important symbol families visible:

- `MMEA5_GMI_*`: GMI read/write client-to-group maps, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masking, and quantization thresholds.
- `MMEA5_ADDRNORM*`: address normalization base/limit/offset/megabase/megalimit registers, DRAM/GMI hole controls, NP2 channel configuration, masking, and megacontrol fields.
- `MMEA5_ADDRDEC*`: address decoder bank/misc config, harvest enable controls, per-decoder chip-select base/mask/config/select fields for decoders `0`, `1`, and `2`.
- `MMEA5_IO_*`: IO read/write client grouping, combine flush timers, burst limits, and priority/urgency/quantization controls, mirroring many GMI patterns.
- `MMEA5_SDP_*`: SDP arbitration, final burst/throttle/error controls, DRAM/GMI/IO priorities, credits, tag reserves, VC credit reserves, and request controls.
- `MMEA5_MISC`, `MMEA5_LATENCY_SAMPLING`, `MMEA5_PERFCOUNTER*`, `MMEA5_EDC_CNT*`, `MMEA5_DSM_CNTL*`: miscellaneous arbitration toggles, latency sampler filters, performance counter configuration/results, error counters, and memory diagnostic/error injection controls.

The dominant convention is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Fields are packed into 32-bit register words using hexadecimal masks with `L` suffixes. Many repeated field layouts are visible: 2-bit client group IDs for CIDs 0-31, 3-bit per-group coefficients, 4-bit column/bank selectors, 8-bit threshold fields, and full high-bit masks such as `0x80000000L`.

Dependencies are implicit: this header depends on matching register-address definitions elsewhere and on AMDGPU helper macros or driver code that applies shifts/masks when programming registers. The chunk itself includes no includes, types, functions, or guards in the visible range.

Integration role: this is ABI/binary-tooling-relevant hardware description data. Incorrect masks or shifts would cause the driver to program wrong MMHUB register bits, affecting memory routing, arbitration, throttling, error handling, performance counters, or diagnostic injection. Tools that parse AMD register headers can use these definitions to map raw MMIO values back to named fields.

Risks and study notes:

- The chunk begins mid-definition and ends mid-`MMEA5_DSM_CNTL2`, so nearby file guard, license, register address definitions, and remaining masks are not visible.
- Repetition makes copy/paste or generation errors hard to spot manually; consistency checks should compare each mask width against its shift and expected field width.
- High-bit masks using `L` may be signed-width sensitive on unusual C targets, though Linux kernel builds target known ABI assumptions.
- Some register comments have no visible field definitions, for example `MMEA5_ADDRNORMDRAM_GLOBAL_CNTL`, `MMEA5_ADDRNORMGMI_GLOBAL_CNTL`, and `MMEA5_DSM_CNTLB`; this may indicate empty/reserved registers or definitions outside the chunk.
- Study this file as a hardware register map, not as algorithmic code: useful questions are field width, packing, read/write domain symmetry, and whether related DRAM/GMI/IO register families stay layout-compatible.
