# Research: sources/bpf-next/include/linux/kho/abi/memblock.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kho/abi/memblock.h`
- Purpose: defines the KHO FDT ABI for serializing memblock `reserve_mem` reservations across kexec.
- Important symbols/config: node names and compatibility strings are `MEMBLOCK_KHO_FDT`, `MEMBLOCK_KHO_NODE_COMPATIBLE`, and `RESERVE_MEM_KHO_NODE_COMPATIBLE`.
- Integration role: describes an FDT subtree where each reservation subnode carries `start` and `size` properties. Post-handover kernels can reconstruct fixed-address reserved regions from that description.
- Risks/study notes: there are no structs here, only string constants and ABI documentation, so correctness depends entirely on matching producers/consumers elsewhere. Any property or compatible-string change is a versioned ABI break.
