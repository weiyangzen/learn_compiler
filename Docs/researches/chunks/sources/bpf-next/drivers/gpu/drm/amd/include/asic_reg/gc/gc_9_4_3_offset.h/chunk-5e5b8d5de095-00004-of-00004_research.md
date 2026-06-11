## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`

This chunk is the tail of a register-offset header for the `gc_9_4_3` block. Its visible purpose is to map symbolic SQ/wavefront-related register names to fixed numeric offsets via `#define`, so other driver code can issue register accesses without hardcoding literals.

Important visible symbols:
- Instruction/debug/flush offsets: `ixSQ_WAVE_INST_DW0`, `ixSQ_WAVE_INST_DW1`, `ixSQ_WAVE_IB_DBG0`, `ixSQ_WAVE_IB_DBG1`, `ixSQ_WAVE_FLUSH_IB`.
- Temporary wave registers: `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP15`, laid out contiguously from `0x026c` to `0x027b`.
- Other wave state: `ixSQ_WAVE_M0`, `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`.
- Interrupt-word aliases: `ixSQ_INTERRUPT_WORD_AUTO_*`, `ixSQ_INTERRUPT_WORD_CMN_*`, and `ixSQ_INTERRUPT_WORD_WAVE_*` all resolve to the same offset `0x20c0`, suggesting multiple semantic interpretations of one register location.

Dependencies and integration role:
- This header depends only on the C preprocessor in the visible chunk; no types, functions, or includes are shown.
- It acts as low-level integration glue between AMD DRM driver code and hardware-specific register layouts. Any code that reads or writes SQ/wave state for this ASIC version would consume these constants.

Risks:
- Multiple names sharing `0x20c0` can hide misuse: code may appear to access distinct registers when it is actually using one shared offset.
- These are raw untyped macros, so mixing this header with offsets from a different ASIC generation would compile cleanly but target the wrong registers.
- The file is version-specific (`gc_9_4_3` in the path), so accidental cross-version reuse is a practical maintenance hazard.

Study notes:
- The contiguous `TTMP` range is a useful anchor for recognizing wave temporary-register numbering in call sites.
- `EXEC_LO`/`EXEC_HI` being split confirms a multiword execution-mask representation.
- The chunk ends at `#endif`, so this is the file’s closing section rather than a complete view of the register map.
