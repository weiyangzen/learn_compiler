# Research: sources/bpf-next/include/linux/objagg.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/objagg.h`
- Purpose: API for object aggregation/deduplication with root objects plus delta objects.
- Important symbols/config: `struct objagg_ops` with root/delta create/destroy hooks and `obj_size`; opaque `objagg`, `objagg_obj`, `objagg_hints`; object get/put/create/destroy; stats structures; optimization hint interfaces and `enum objagg_opt_algo_type`.
- Dependencies/integration: standalone generic utility, likely used by networking/switch offload code to compress repeated objects into shared roots plus deltas.
- Risks/study notes: API design assumes caller-supplied semantic equivalence via `delta_check`; ownership of returned `root_priv`/`delta_priv` is callback-managed, so lifetime bugs will be caller-side.
