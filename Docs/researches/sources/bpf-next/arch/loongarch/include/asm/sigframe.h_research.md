# Research: sources/bpf-next/arch/loongarch/include/asm/sigframe.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/sigframe.h`
- Purpose/keys: defines `struct rt_sigframe` as `siginfo + ucontext`.
- Deps/role: kernel signal delivery/restoration ABI.
- Risks/notes: user-visible frame layout must remain stable.
