# Research: sources/bpf-next/arch/arc/include/asm/shmparam.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/shmparam.h`
Defines `SHMLBA` as `2 * PAGE_SIZE` and forces SHMLBA enforcement. Integration role is SysV shared-memory alignment policy, likely reflecting cache-bin concerns.
