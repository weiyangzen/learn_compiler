# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_hwseq.h

Source group: `group-001427-4d7bc205f01c`
Grouped report: `Docs/researches/groups/group-001427-4d7bc205f01c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_hwseq.h`
- Purpose: Public declaration surface for the DCN1 hardware-sequencer implementation.
- Important symbols/configuration:
  - Exposes constructor `dcn10_hw_sequencer_construct`.
  - Declares the major entry points implemented in `dcn10_hwseq.c`: stream timing, pipe programming, bandwidth prep/optimize, cursor/csc/gamma, power gating, stereo, clock control, hw logging, and underflow/status helpers.
  - Also advertises interop with older DCE routines (`dce110_apply_ctx_to_hw`, `dce110_power_down`, `dce110_*` audio/backlight/link helpers), which signals that DCN1 reuses large parts of DCE sequencing.
- Dependencies:
  - Includes `core_types.h` and `hw_sequencer_private.h`; almost every prototype operates on `struct dc`, `struct pipe_ctx`, `struct dc_state`, or hardware block abstractions declared elsewhere.
- Integration role: Serves as the boundary between DCN1 sequencing code and the constructor/binding layer in `dcn10_init.c`, plus any other display-core modules that need direct prototypes.
- Risks:
  - The header mixes pure DCN1 APIs with inherited DCE routines, so ownership is not obvious from names alone.
  - A few declared functions are not visible in the provided subset (`dcn10_get_hw_state`, `dcn10_clear_status_bits`, `dcn10_disconnect_pipes`), so readers should not assume full local coverage from this manifest.
- Study notes:
  - Use this file as an index of the DCN1 sequencing surface.
  - Group the prototypes by responsibility: init/reset, per-pipe programming, synchronization/locking, color/cursor, and bandwidth/power.
