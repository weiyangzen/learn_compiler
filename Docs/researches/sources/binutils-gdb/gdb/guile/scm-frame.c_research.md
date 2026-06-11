# Research: sources/binutils-gdb/gdb/guile/scm-frame.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-frame.c`
- Purpose: exposes stack frames as eq?-able `<gdb:frame>` smobs, keyed per inferior so repeated wrapping returns the same Scheme object when possible.
- Important symbols: `frame_smob` stores `frame_id`, `gdbarch`, owning `inferior`, and the `frame_id_is_next` hack for corrupt-stack tail frames; registry key `frscm_inferior_data_key` holds per-inferior frame maps.
- Dependencies/integration: wraps frame APIs such as `frame_find_by_id`, `get_prev_frame`, `get_frame_block`, `find_frame_funname`, `read_var_value`, `select_frame`, and uses other Guile wrappers for blocks, symbols, SALs, values, and architectures.
- Risks/study notes: validity depends both on inferior lifetime and current inferior identity, so changing inferiors invalidates access even if the frame id still exists elsewhere; corrupt-stack handling is subtle and worth tracing before modifying equality/lookup behavior; many methods first map smob back to `frame_info_ptr`, which may fail after execution advances.
