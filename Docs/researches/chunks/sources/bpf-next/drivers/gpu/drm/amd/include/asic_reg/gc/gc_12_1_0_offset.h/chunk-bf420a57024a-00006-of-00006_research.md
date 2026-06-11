## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

Partial view of a generated-style AMD GPU register offset header for GC 12.1.0. This chunk closes a run of `#define` constants and the header guard.

Important visible symbols are wavefront state/debug register indices:

- `ixSQ_WAVE_TTMP10` through `ixSQ_WAVE_TTMP15`: mapped to offsets `0x0276` through `0x027b`.
- `ixSQ_WAVE_M0`: mapped to `0x027d`.
- `ixSQ_WAVE_EXEC_LO`: mapped to `0x027e`.
- `ixSQ_WAVE_EXEC_HI`: mapped to `0x027f`.

These constants are likely consumed by AMDGPU driver code that needs symbolic names for hardware register/index accesses. The `SQ_WAVE_*` names indicate shader queue wave state fields, including temporary trap registers, `M0`, and low/high halves of the execution mask.

Dependencies visible here are minimal: this is a preprocessor-only header with no includes or types in the chunk. Integration is via C/C++ source including this offset header and using the constants in register access macros or tables elsewhere.

Risks are typical for hardware ABI/register headers: the numeric values must exactly match the target ASIC specification. Any typo or drift can cause incorrect register reads/writes, broken debugging, GPU hangs, or silent misdiagnosis. Since this is only the tail of the file, also verify that the omitted preceding line before `0x0275` has a complete `#define` name.

Study notes: treat this file as data, not logic. Review usage sites for `ixSQ_WAVE_EXEC_LO/HI` and `ixSQ_WAVE_TTMP*` to understand whether these offsets are read-only debug state, writable control state, or part of trap/wave inspection paths.
