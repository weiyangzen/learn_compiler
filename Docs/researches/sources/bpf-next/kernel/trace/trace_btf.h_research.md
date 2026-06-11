# Research: sources/bpf-next/kernel/trace/trace_btf.h

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_btf.h`
- Purpose: public local header for the BTF helper functions implemented in `trace_btf.c`.
- Important symbols/configuration: prototypes for `btf_find_func_proto()`, `btf_get_func_param()`, and `btf_find_struct_member()`.
- Dependencies: `<linux/btf.h>`.
- Integration role: exposes the minimal BTF helper surface to other trace compilation units.
- Risks and study notes: ownership/error conventions are not encoded in the types; callers must know that `btf_find_func_proto()` transfers a BTF ref and that the other helpers may return `ERR_PTR()` as well as `NULL`.
