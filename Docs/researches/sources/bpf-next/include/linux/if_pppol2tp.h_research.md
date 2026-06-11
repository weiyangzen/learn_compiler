# Research: sources/bpf-next/include/linux/if_pppol2tp.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_pppol2tp.h`
- Purpose: umbrella include for kernel PPPoL2TP support.
- Important symbols: none beyond pulling in IPv4/IPv6 types and `uapi/linux/if_pppol2tp.h`.
- Dependencies/integration: used to make PPPoL2TP kernel code see both socket-address ABI and IP types.
- Risks: no kernel-private logic here.
- Study notes: essentially a compatibility/include aggregation header.
