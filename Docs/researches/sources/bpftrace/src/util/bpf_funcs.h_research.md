# Research: sources/bpftrace/src/util/bpf_funcs.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/bpf_funcs.h`
Minimal declaration of `operator<<` for `bpf_func_id`, depending on `<bpf/bpf.h>`. It exists to make helper IDs printable across the codebase. Study note: no namespace wrapper here, so the operator is global.
