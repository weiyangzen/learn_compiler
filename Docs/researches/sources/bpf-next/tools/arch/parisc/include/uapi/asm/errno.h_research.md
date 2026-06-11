# Research: sources/bpf-next/tools/arch/parisc/include/uapi/asm/errno.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/parisc/include/uapi/asm/errno.h`
- Purpose: parisc-specific errno numbering table, mixing HP-UX-compatible values with Linux-only extensions.
- Important symbols and deps: explicit errno values, aliases like `ECANCELLED`/`ECANCELED`, `EDEADLOCK`, `EFSCORRUPTED`.
- Integration/risk/study notes: comment clearly separates HP-UX-inherited numbering from Linux additions; compatibility consumers should not assume generic Linux errno values.
