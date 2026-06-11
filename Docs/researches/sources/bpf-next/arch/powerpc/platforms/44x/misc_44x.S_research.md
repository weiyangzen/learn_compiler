# Research: sources/bpf-next/arch/powerpc/platforms/44x/misc_44x.S

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/misc_44x.S`
Purpose: tiny assembly helpers for AS1 byte accesses by temporarily switching MSR address-space state.
Key symbols/config: `_GLOBAL(as1_readb)`, `_GLOBAL(as1_writeb)`, MSR save/restore around `lbz`/`stb`.
Dependencies/integration: declared in `44x.h`, used by low-level board code needing AS1-space MMIO access.
Risks/study notes: very timing/order sensitive; `sync`/`isync` barriers are part of the functional contract.
