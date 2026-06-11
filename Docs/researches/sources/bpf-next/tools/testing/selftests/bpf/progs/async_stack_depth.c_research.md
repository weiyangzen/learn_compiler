# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/async_stack_depth.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/async_stack_depth.c`
- Purpose: verifier-negative test for combined stack-depth accounting across async callbacks and pseudo-calls.
- Important symbols/config: hash map `hmap` stores `struct hmap_elem { struct bpf_timer timer; }`; `timer_cb()` uses a 256-byte stack frame; `bad_timer_cb()` uses a 300-byte frame and calls `timer_cb()`; two TC programs are annotated `__failure __msg("combined stack size of 2 calls is")`.
- Dependencies/integration: uses `bpf_timer_set_callback()` as the async-call root and `bpf_misc.h` verifier expectation annotations.
- Risks/study notes: this file is purely verifier-oriented; the stack sizes are intentionally tuned to exceed limits when combined through callback registration or explicit call chains.
