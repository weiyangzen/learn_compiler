# Research: sources/bpftrace/src/util/bpf_names.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/bpf_names.h`
Declares name sanitization and inline helpers for probe function names, section names, and watchpoint-setup probe naming. This is lightweight codegen naming policy shared by probe compilation paths. Study note: section names are prefixed with `"s_"`, which is a convention other tooling likely depends on.
