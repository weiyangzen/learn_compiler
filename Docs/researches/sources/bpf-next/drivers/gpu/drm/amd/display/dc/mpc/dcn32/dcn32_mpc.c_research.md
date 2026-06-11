# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.c

Source group: `group-001437-859b10dbc8bf`
Grouped report: `Docs/researches/groups/group-001437-859b10dbc8bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.c`
- Purpose: DCN3.2 implementation for movable color-management blocks attached per MPCC. It adds post-blend 1D LUT, MPCC-local shaper, MPCC-local 3DLUT, and associated memory-power handling while reusing most DCN3 logic for the rest.
- Important symbols/configuration:
  - `mpc32_mpc_init` extends `mpc3_mpc_init` by enabling low-power modes for `MPCC_MCM_*` memories and OGAM.
  - Post-1D LUT path: `mpc32_power_on_blnd_lut`, `mpc32_get_post1dlut_current`, `mpc32_configure_post1dlut`, `mpc32_program_post1dluta/b_settings`, `mpc32_program_post1dlut_pwl`, `mpc32_program_post1dlut`.
  - MPCC-local shaper/3DLUT path mirrors DCN3 RMU logic, but targets `MPCC_MCM_*` registers instead of global RMUs.
  - `mpc32_set_3dlut_mode` explicitly sets movable CM location to pre-blend for now.
  - `dcn32_mpc_funcs` swaps in the new `program_shaper`, `program_3dlut`, and `program_1dlut`, but still reuses DCN3 denorm/CSC/OGAM and DCN1 plane plumbing.
- Dependencies: includes `dcn30/dcn30_mpc.h` and reuses its shared struct types, register helpers, LUT/matrix programming helpers, conversion helpers, and debug flags from `dc.h`.
- Integration role: this is the generation pivot from shared RMU color resources to per-MPCC movable color management resources (`MCM`), while leaving legacy OGAM/output CSC paths intact.
- Risks:
  - `mpc32_power_on_shaper_3dlut` checks `enable_mem_low_power.bits.mpc` rather than a CM-specific bit, which may be intentional but is easy to misread.
  - `mpc32_program_post1dlut` powers on/off based on `bits.cm`, different from shaper/3DLUT gating.
  - Large repeated region programming blocks are error-prone and hard to diff.
  - Movable CM is not truly movable yet; `mpc32_set_3dlut_mode` hardcodes location `0`.
- Study notes:
  - Compare function bodies to the DCN3 RMU implementations; they are mostly structural copies retargeted to `MPCC_MCM_*`.
  - The extra “last base value” write in `mpc32_program_post1dlut_pwl` is notable and specific to the post-1D LUT path.
