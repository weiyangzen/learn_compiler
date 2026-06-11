# Research: sources/bpf-next/include/linux/start_kernel.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/start_kernel.h`
- Purpose / key symbols / deps: single-purpose declaration of `start_kernel()` with `asmlinkage`, `__init`, and `__noreturn`.
- Integration / risks / study notes: this is a boot entry-point declaration header, not a behavioral definition. ABI relevance is the calling convention and section attributes.
