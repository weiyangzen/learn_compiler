# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_pp.h

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_pp.h`
- Purpose: declarations and indexing macro for ENIC port-profile helpers.
- Important symbols: `ENIC_PP_BY_INDEX` resolves self vs VF profile storage after calling `enic_is_valid_pp_vf()`, plus prototypes for set/get request processing.
- Dependencies: coupled to `struct enic` and `struct enic_port_profile`.
- Integration role: shared header for `enic_main.c` and `enic_pp.c`.
- Risks/study notes: the macro hides control flow and assigns `pp = NULL` on failure, so callers must check the separate `err` path rather than relying on pointer state alone.
