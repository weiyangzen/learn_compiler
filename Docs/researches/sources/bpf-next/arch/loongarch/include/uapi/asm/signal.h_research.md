# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/signal.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/signal.h`
- Purpose/keys: signal stack size defaults `MINSIGSTKSZ` and `SIGSTKSZ`, then generic signal API include.
- Deps/role: userspace signal ABI.
- Risks/notes: fixed stack-size constants affect altstack users.
