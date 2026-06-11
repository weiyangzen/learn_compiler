## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style hardware register bitfield header for AMD DCN 3.1.5 display timing/output generator blocks. It defines `#define` constants for field shifts and masks, with names following `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible region covers the tail of `OTG0`, full repeated blocks for `OTG1` and `OTG2`, and part of `OTG3`.

Important register groups visible include timing (`OTG*_OTG_H_TOTAL`, `V_TOTAL`, blank/sync ranges), trigger controls (`TRIGA`, `TRIGB`, manual trigger), master enable/control, interlace/stereo state, status counters, snapshot registers, update locks, vertical interrupt controls, CRC windows/data/signature masks, static-screen detection, global sync/update controls, DRR timing, DSC start position, pipe update status, clock/reset, and spare registers.

There are no functions, structs, includes, or runtime dependencies in the visible chunk. Integration is by macro consumption from AMDGPU/DC display code that writes or reads MMIO registers using these field masks and shifts. The repeated `OTG0`/`OTG1`/`OTG2`/`OTG3` naming indicates per-pipe register instances with mostly identical bit layouts.

Risks are typical for register definition headers: a wrong shift or mask silently programs the wrong hardware bits; duplicated per-instance blocks can hide copy/paste generation errors; `L`-suffixed 32-bit-looking constants such as `0x80000000L` depend on callers treating values as register-width masks; and the chunk boundary starts and ends mid-file, so header guards, includes, and surrounding address definitions are not visible here.

Study notes: read each pair as “field value is shifted by `__SHIFT` and constrained by `_MASK`.” Many coordinate/timing fields use 15-bit masks split low/high halves (`0x00007FFF`, `0x7FFF0000`), CRC channel data uses 16-bit halves, and interrupt/status registers commonly group occurred/int/clear/mask/type bits at fixed nibble offsets. For behavior, this file only supplies ABI-level bit layout; semantics must come from the consuming driver code or hardware docs.
