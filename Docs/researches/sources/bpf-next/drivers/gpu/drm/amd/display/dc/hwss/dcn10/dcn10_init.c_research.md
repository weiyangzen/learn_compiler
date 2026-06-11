# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_init.c

Source group: `group-001427-4d7bc205f01c`
Grouped report: `Docs/researches/groups/group-001427-4d7bc205f01c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_init.c`
- Purpose: Binds function tables for DCN1 by populating `struct hw_sequencer_funcs` and `struct hwseq_private_funcs`.
- Important symbols/configuration:
  - `dcn10_funcs`: public `dc->hwss` operations used by higher display-core layers. Mixes DCN1-specific entries (`dcn10_program_gamut_remap`, `dcn10_prepare_bandwidth`, `dcn10_pipe_control_lock`) with reused DCE/DCN2 routines (`dce110_apply_ctx_to_hw`, `dcn20_program_front_end_for_ctx`).
  - `dcn10_private_funcs`: lower-level `dc->hwseq->funcs` callbacks for internal sequencing, including pipe init/programming, power gating, VGA disable, BIOS init, and input/output transfer functions.
  - `dcn10_hw_sequencer_construct`: single constructor that installs both tables.
- Dependencies:
  - Depends on `hw_sequencer_private.h`, `dce110/dce110_hwseq.h`, `dcn10/dcn10_hwseq.h`, and `dcn20/dcn20_hwseq.h`.
  - The explicit reference to `dcn20_program_front_end_for_ctx` is notable: DCN1 adopts a newer front-end programming routine from DCN2 in this tree.
- Integration role: Central dispatch configuration point; without this file, `dc->hwss`/`dc->hwseq->funcs` would not resolve to concrete generation-specific behavior.
- Risks:
  - Cross-generation table composition can hide behavior changes. For example, a DCN1 build path may actually execute DCE110 or DCN20 code for specific phases.
  - `NULL` entries (`apply_ctx_for_surface`, `disable_stream_gating`, `enable_stream_gating`, `dsc_pg_control`, `init_blank`) define capability gaps that callers must tolerate.
- Study notes:
  - This file is the fastest way to answer “which implementation actually runs for operation X on DCN1?”
  - Compare table entries against the large implementation file to understand which logic is native DCN1 versus inherited.
