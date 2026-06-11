# Research: sources/bpf-next/tools/sched_ext/include/scx/common.bpf.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/common.bpf.h`
This is the central BPF support header for sched_ext programs. It aggregates `vmlinux.h`, libbpf headers, shared exit-info and enum headers, declares many sched_ext and generic BPF kfuncs, and defines verifier/toolchain helpers such as `RESIZABLE_ARRAY`, `MEMBER_VPTR`, `ARRAY_ELEM_PTR`, `__sink`, `READ_ONCE`/`WRITE_ONCE`, time helpers, cpumask iterators, shadow structs for `rq` and `irqtime`, and wrappers like `scx_bpf_error()` / `scx_bpf_dump()`. Its integration role is foundational: every example scheduler uses these abstractions to bridge kernel-version drift, verifier constraints, and runtime feature detection. Risks center on hidden complexity in macros and compat shims; many helpers deliberately manipulate verifier precision or depend on CO-RE/BTF behavior, so debugging failures often starts here.
