## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

**Purpose**  
Auto-generated MMIO register-offset header for AMD DCN 3.1.2 display hardware. It exposes register names as preprocessor constants and groups them by hardware `addressBlock` comments, acting as the offset layer between driver register programming code and the underlying display/audio/DMU blocks.

**Important symbols and configuration patterns**  
The file is almost entirely `#define reg... <offset>` plus paired `#define reg..._BASE_IDX <n>`, guarded by `_dcn_3_1_2_OFFSET_HEADER`.  
Visible block families include:

- `AZCONTROLLER*`, `AZENDPOINT*`, `AZINPUTENDPOINT*`, `AZALIA*`, `AZF0*`: HDA/Azalia audio controller, codec root, streams, output/input endpoints.
- `DCCG_*`, `PHYPLL*`, `DP_DTO*`, `DPPCLK*`, `DSCCLK*`, `SYMCLK*`: display clock-generation and DTO programming.
- `DC_PERFMON*`: repeated perfmon register sets for several IP blocks.
- `DMCU_*`, `DMCUB_*`, `DMU_*`: display microcontroller / DMCUB control, memory windows, interrupts, scratch regs, inbox/outbox mailboxes.
- `DWB_*`, `MCIF_WB_*`: display writeback and writeback memory interface.
- `MMHUBBUB_*`, `DCHUBBUB_*`, `DCN_VM_*`: hubbub, VM, watermark, compression, power, timeout, and memory-mapping controls.
- `HUBP0_*`, `HUBPREQ0_*`: one HUBP/HUBPREQ instance’s surface, flip, prefetch, VM, TTU, and viewport programming.
- `VGA_*`, `CRTC8_*`, `SEQ8_*`, `MCIF_*`: VGA legacy path and memory client interface.

Patterns worth noting:

- Multiple symbolic names intentionally alias the same offset, usually for different bitfield interpretations of a shared register. Examples visible here:
  - `regAZCONTROLLER0_GLOBAL_CAPABILITIES`, `MINOR_VERSION`, `MAJOR_VERSION` all map to `0x4b7000`.
  - `CORB_CONTROL`, `CORB_STATUS`, `CORB_SIZE` share one offset.
  - `RIRB_CONTROL`, `RIRB_STATUS`, `RIRB_SIZE` share one offset.
- `BASE_IDX` varies by block (`0`, `1`, `2`, `3`) and is part of the addressing scheme consumer macros/functions will use.
- `addressBlock` comments and `base address` comments are metadata for block origin; the actual usable values in this header are the `reg...` defines.

**Dependencies**  
This chunk has no C functions or structs and only depends on the C preprocessor. In practice it is meant to be consumed by other AMD display driver headers/source that provide:

- register field masks/shifts for the same IP version,
- register access helpers/macros,
- per-block programming sequences.

Those consumers are not shown here, so field semantics cannot be derived from this file alone.

**Integration role**  
This header is part of the hardware-definition layer for DCN 3.1.2. Driver code can stay symbolic (`regDMCUB_INTERRUPT_STATUS`, `regHUBPREQ0_DCSURF_FLIP_CONTROL`, etc.) instead of hardcoding addresses, which is important for:

- ASIC-version-specific register selection,
- low-level firmware/driver interoperability,
- correctness of MMIO programming across many display sub-blocks.

Because it defines hardware-facing offsets, it is effectively part of the driver’s internal hardware ABI.

**Risks**  
- Wrong offsets here would misprogram hardware globally; impact is high despite the file being “just macros.”
- Same-address aliases make misuse easy if code pairs the wrong offset symbol with the wrong field definitions.
- Version coupling is strict: these offsets are for `dcn_3_1_2`; reusing them with another DCN generation would be unsafe.
- The chunk is truncated mid-`HUBPREQ0_VBLANK_PARAMETERS_...`, so this is only a partial view of the file.

**Study notes**  
- Read this file as a register map, not logic.
- The fastest way to study it is by block family: audio/Azalia, clocks/DCCG, microcontrollers/DMU-DMCUB, hubbub/VM, writeback, HUBP/HUBPREQ.
- When tracing real behavior, pair an offset from this file with the corresponding mask/shift header and the block’s programming code in DRM AMD DC.
