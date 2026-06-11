# Research: sources/bpf-next/arch/microblaze/include/asm/checksum.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/checksum.h`
Purpose: arch override for TCP/UDP pseudo-header checksum accumulation. `csum_tcpudp_nofold()` uses inline asm `add/addc`; endian-specific packing changes the `len+proto` contribution under `__MICROBLAZEEL__`.
