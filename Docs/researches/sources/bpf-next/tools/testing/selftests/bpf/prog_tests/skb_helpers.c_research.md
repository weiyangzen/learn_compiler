# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_helpers.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_helpers.c`
- Purpose: smoke test for skb helper behavior under `BPF_PROG_TYPE_SCHED_CLS`.
- Important symbols/configuration: only seeds `wire_len`, `gso_segs`, and `gso_size`, loads `./test_skb_helpers.bpf.o`, and runs it once.
- Dependencies: `pkt_v4`, `bpf_prog_test_load`, and `bpf_prog_test_run_opts`.
- Integration role: minimal harness ensuring the paired BPF object loads and executes against an skb-shaped context.
- Risks: assertions are shallow; it only checks load and test-run success, so semantic regressions inside the BPF program may go unnoticed unless that program self-validates.
- Study notes: unlike `skb_ctx.c`, this file delegates almost all checking to the BPF side.
