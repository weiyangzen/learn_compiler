# Research: sources/bpf-next/lib/raid6/test/test.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/raid6/test/test.c`
- Purpose: userspace regression test that exercises all available RAID-6 syndrome and recovery algorithms across failure combinations.
- Important symbols: `makedata()`, `test_disks()`, `main()`. Global aligned buffers `data`, `recovi`, `recovj`, and `dataptrs` simulate 16 disks including P/Q.
- Dependencies: `<linux/raid/pq.h>` provides `raid6_algos`, `raid6_recov_algos`, `raid6_call`, `raid6_dual_recov`, and `raid6_select_algo()`.
- Integration role: validates recovery backends against every syndrome generator, including incremental XOR update scenarios when `.xor_syndrome` exists.
- Risks: random data comes from libc `rand()` without seeding control; DQ recovery case is deliberately skipped as equivalent to RAID-5-style reconstruction plus recomputed Q.
- Study notes: test flow is “generate good P/Q, corrupt selected targets by redirecting pointers, recover, compare”; second phase simulates read-modify-write by toggling `xor_syndrome()` around regenerated data.
