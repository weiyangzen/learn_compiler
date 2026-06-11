## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

This chunk is a hardware register offset header for AMD DCN 3.5.0 display/audio blocks. It contains only preprocessor constants: register/indirect-register names mapped to numeric offsets plus companion `_BASE_IDX` values for register access address spaces. There are no functions, structs, includes, or runtime logic in the visible portion.

Important symbols/configuration:
- Include guard: `_dcn_3_5_0_OFFSET_HEADER`.
- `reg*` macros name directly addressed registers, usually paired with `reg*_BASE_IDX`.
- `ix*` macros name indexed/indirect register offsets used through index/data register windows.
- Address-block comments organize constants by hardware block, including Azalia/HDA audio controller, DCCG clock generation, DMU/DMCUB, MMHUBBUB, DCHUBBUB, perfmon, stream, endpoint, and input-endpoint blocks.
- Visible base index values include `1`, `2`, and `3`; consumers must use the matching base index with the offset.
- Several aliases intentionally share the same numeric address, such as `regGLOBAL_CAPABILITIES`, `regMINOR_VERSION`, and `regMAJOR_VERSION` all at `0x4b7000`, and immediate-command data/index registers sharing `0x4b7018`.

Dependencies and integration role:
- The file is self-contained but is meant to be included by AMD DRM/DC display code that performs MMIO or indexed register access.
- It likely pairs with separate mask/shift/value headers for bitfield-level access, though those are not visible here.
- The constants form a hardware/software ABI boundary: driver code depends on these exact offsets to program display clocks, audio endpoints, DMCUB mailboxes/scratch registers, interrupt destinations, power-gating controls, CRC/perf counters, memory windows, and writeback buffers.

Risks:
- Manual edits are high risk because a single wrong offset or `_BASE_IDX` can route register access to the wrong block.
- Repeated endpoint/stream/input-endpoint definitions are easy to desynchronize across instances.
- Shared-address aliases must not be deduplicated blindly; names represent different semantic fields or access interpretations.
- This is a partial chunk and ends mid-definition at `regDCHUBBUB_DCC_STAT2`, so completeness cannot be assessed from the prompt.

Study notes:
- Treat this as generated hardware map data rather than normal hand-authored C logic.
- Read by block: `az*` covers HDMI/DisplayPort audio codec/controller surfaces; `DCCG` covers clock/resync/DTO controls; `DMU`/`DMCUB` covers display microcontroller, interrupts, mailboxes, scratch, memory regions; `MMHUBBUB`/`DCHUBBUB` covers memory hub, VM, security, CRC, and request-path controls.
- When tracing usage, search for the exact macro name plus its `_BASE_IDX` pair.
