# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/wq_failures.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/wq_failures.c`
- Purpose: negative verifier tests for bad workqueue initialization/callback setup.
- Key symbols: failures for non-map second arg, mismatched map ownership, wrong pointer type, non-zero offset into `struct bpf_wq`, and non-constant offset (`unknown` arithmetic).
- Dependencies/integration: same workqueue kfunc surface as `wq.c`, with `__log_level(2)` and anchored `__msg` checks.
- Risks/study notes: this file is mainly about verifier-side structural validation of `bpf_wq *` provenance and constant-offset requirements.
