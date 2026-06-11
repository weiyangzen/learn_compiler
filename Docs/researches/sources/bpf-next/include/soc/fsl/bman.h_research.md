# Research: sources/bpf-next/include/soc/fsl/bman.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/bman.h`
High-level API for Freescale/NXP BMan buffer pools plus the low-level `struct bm_buffer` wire/storage layout. Important helpers reconstruct/store 48-bit buffer addresses and BPIDs (`bm_buf_addr`, `bm_buffer_set64`, `bm_buffer_set_bpid`); management APIs include `bman_new_pool`, `bman_release`, `bman_acquire`, and probe-state queries.

Integration role is the software facade over BMan hardware pools. Risks are partial-width addressing (48-bit), endian conversion, and pool/ring liveness errors surfaced as timeout or negative return codes. Study note: this header mixes exact hardware descriptor format with a driver-facing resource API.
