# Research: sources/bpf-next/arch/arm64/mm/extable.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/extable.c`
Exception-table fixup handlers for uaccess copies, error-zero semantics, BPF, and unaligned zero-padded loads. Key functions are `insn_may_access_user()` and `fixup_exception()`, which consult exception-table metadata to decide if a kernel fault can be recovered. Integration role is central to making low-level assembly uaccess sequences recoverable; risk lies in matching ESR write/read direction against encoded extable metadata.
