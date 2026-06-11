# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_raw_stack.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_raw_stack.c`
Exercises raw stack initialization through `bpf_skb_load_bytes()`, including valid initialization, corruption of spilled registers, bounds errors, zero/negative lengths, and large accesses. Important symbols are the many tc/socket programs centered on `r6 = r10 + off` stack destinations and subsequent reads that distinguish initialized raw bytes from preserved spilled pointers. Integration role is verifier stack-state modeling coverage for helper-written stack memory; study notes are that helper writes can intentionally destroy spill metadata, which is the core of several reject cases.
