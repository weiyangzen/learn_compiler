# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_ctx.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_ctx.c`
- Purpose: validates `bpf_prog_test_run_opts()` handling of `struct __sk_buff` input/output context for `BPF_PROG_TYPE_SCHED_CLS`.
- Important symbols/configuration: initializes many writable/read-only-ish skb fields, intentionally sets invalid combinations (`ctx_size_* == 0`, non-zero `len`, `tc_index`, `hash`, `sk`) and then checks successful context mutation on valid input.
- Dependencies: `bpf_prog_test_load("./test_skb_ctx.bpf.o", ...)`, `pkt_v4` from `network_helpers.h`, and libbpf test-run APIs.
- Integration role: exercises kernel-side test-run validation rules for skb contexts and confirms that the BPF program can update expected fields in-place.
- Risks: depends on exact kernel validation policy for test-run skb contexts; changes to allowed/disallowed fields would change expected failures.
- Study notes: the final assertions make this a good reference for which skb fields are preserved vs. writable across test-run boundaries.
