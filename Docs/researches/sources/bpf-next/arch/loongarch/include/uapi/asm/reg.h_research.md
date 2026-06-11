# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/reg.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/reg.h`
- Purpose/keys: numeric indices for saved GPRs and CSR fields in exception/register dumps plus `LOONGARCH_EF_SIZE`.
- Deps/role: used by debuggers, ptrace tooling, and possibly crash analyzers.
- Risks/notes: user-visible numbering ABI.
