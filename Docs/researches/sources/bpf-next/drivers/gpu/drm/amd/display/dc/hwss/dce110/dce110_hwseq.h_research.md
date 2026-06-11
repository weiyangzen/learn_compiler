# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce110/dce110_hwseq.h

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce110/dce110_hwseq.h`
- Purpose: public declaration surface for the DCE11 hardware sequencer implementation.
- Important symbols:
  - Constructor: `dce110_hw_sequencer_construct(struct dc *dc)`.
  - Commit/control entry points: `dce110_apply_ctx_to_hw()`, `dce110_apply_single_controller_ctx_to_hw()`, stream/audio blank/unblank helpers, eDP power/backlight helpers, bandwidth helpers.
  - Utility exports reused by variants: `build_audio_output()`, `translate_to_dto_source()`, `populate_audio_dp_link_info()`, `enable_fbc()`.
- Dependencies/integration:
  - Includes `core_types.h` and `hw_sequencer_private.h`, so this header exposes interfaces in terms of DC core structs rather than standalone types.
  - Downstream variants (`dce112`, `dce120`, `dce60`, `dce80`) include this header to inherit or reuse DCE11 behavior.
- Risks:
  - The header exposes many concrete helper functions, not just the constructor, so other generations can become tightly coupled to DCE11 internals.
  - No comments document which APIs are variant hooks versus generic helpers.
- Study notes:
  - This file is the map of which parts of `dce110_hwseq.c` are meant to be reused externally.
  - Cross-check declarations here against the function table in `dce110_hwseq.c` to distinguish direct-call utilities from vtable-installed behavior.
