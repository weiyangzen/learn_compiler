# Research: sources/bpf-next/arch/loongarch/kernel/access-helper.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/access-helper.h`
- Purpose/keys: tiny helpers `__get_inst()` and `__get_addr()` choosing between `get_user()` and `get_kernel_nofault()`.
- Deps/role: shared utility for instruction/address fetch in code that may inspect user or kernel memory.
- Risks/notes: keeps fault behavior explicit through the `user` boolean.
