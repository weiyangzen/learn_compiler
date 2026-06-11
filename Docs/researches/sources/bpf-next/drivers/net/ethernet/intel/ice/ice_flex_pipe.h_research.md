# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_flex_pipe.h

Source group: `group-002499-38d8552a3183`
Grouped report: `Docs/researches/groups/group-002499-38d8552a3183_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_flex_pipe.h`
- Purpose: public header for the flex-pipe layer.
- Important symbols/config: exports change-lock APIs, protocol-offset lookup, tunnel port setters, DVM boost updates, PTYPE enable test, profile/flow association APIs, package init/table lifecycle APIs, and package-buffer allocation helpers.
- Dependencies: includes `ice_type.h`; exposed types come from core HW structs plus flow/tunnel/profile enums declared elsewhere.
- Integration role: this is the boundary consumed by higher driver code and by `ice_flow.c`; it exposes both lifecycle entry points (`ice_init_hw_tbls`, `ice_fill_blk_tbls`) and runtime mutation entry points (`ice_add_prof`, `ice_add_prof_id_flow`, `ice_rem_prof`).
- Risks: the API surface mixes several responsibilities (package lifecycle, tunnel config, profile programming, buffer utilities), so callers need the right sequencing and locking discipline from the implementation.
- Study notes: pair each declaration with its implementation in `ice_flex_pipe.c`; the most central exported contracts for this subset are profile add/remove/associate and HW table init/fill/free.
