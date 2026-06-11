# Research: sources/bpf-next/tools/perf/util/dwarf-aux.h

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/dwarf-aux.h`
Public contract for the DWARF helper layer: it exposes CU/DIE lookup APIs, type and variable resolution, inline/function walkers, `line_walk_callback_t`, callback return semantics for `die_find_child`, `struct die_var_type`, and frame/CFA lookup; it includes elfutils DWARF headers directly, so callers are coupled to libdw types.  
Study notes/risk: the header mixes stable public helpers with semi-internal ones like `__die_get_real_type`, and some ownership/lifetime rules are only implicit from implementation comments (for example lists/scopes allocated by helper functions), so consumers need the `.c` file for correct memory and error-handling expectations.
