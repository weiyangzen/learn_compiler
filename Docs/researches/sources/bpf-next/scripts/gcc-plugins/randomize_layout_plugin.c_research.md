# Research: sources/bpf-next/scripts/gcc-plugins/randomize_layout_plugin.c

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gcc-plugins/randomize_layout_plugin.c`
Structure-layout randomization plugin driven by a 256-bit seed from `randomize_layout_seed.h`. Important pieces are the `randomize_layout` / `no_randomize_layout` / `randomize_considered` / `randomize_performed` attributes, the `shuffle()` pipeline (`full_shuffle()` vs `performance_shuffle()`), `relayout_struct()`, `finish_type()`, `randomize_layout_finish_decl()`, and the `find_bad_casts` GIMPLE pass that diagnoses casts made unsafe by randomized layouts. It integrates through GCC type-finalization and decl-finalization callbacks plus an SSA-adjacent pass after `"ssa"`. Risks are high because this rewrites ABI-relevant field order: the implementation has many heuristics and exemptions (`/uapi/`, special VirtualBox names, flexible arrays, `container_of`, `IS_ERR`), and the visible language gate looks suspicious for excluding C++.
