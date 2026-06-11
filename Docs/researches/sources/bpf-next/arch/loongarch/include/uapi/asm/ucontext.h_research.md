# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/ucontext.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/ucontext.h`
- Purpose/keys: defines `struct ucontext` with explicit large padding before `uc_mcontext` to preserve future extensibility.
- Deps/role: userspace-visible signal frame ABI.
- Risks/notes: comments explain the layout rationale; this should be treated as frozen ABI.
