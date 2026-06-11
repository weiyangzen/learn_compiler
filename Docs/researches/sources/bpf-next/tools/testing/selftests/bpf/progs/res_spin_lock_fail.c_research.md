# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/res_spin_lock_fail.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/res_spin_lock_fail.c`
Purpose: negative verifier/runtime-contract cases for resource spin locks. It checks bad argument provenance/offset, AA deadlock, mismatched unlock variants, out-of-order unlock, variable offsets, nonexistent lock metadata in maps/kptrs, and includes a couple of successful “out of order acquire but ordered release” cases. Study note: this file documents the API’s structural requirements very explicitly via expected messages.
