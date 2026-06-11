# Research: sources/bpf-next/arch/powerpc/include/asm/shmparam.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/shmparam.h`
- Defines PowerPC shared-memory attach alignment.
- The only symbol is `SHMLBA`, set to `PAGE_SIZE`.
- Integration role is SysV SHM ABI conformance.
- Study note: there is no extra PPC-specific huge alignment rule here.
