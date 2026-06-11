# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq_codel.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fq_codel.json`
Purpose: option matrix and limit-trimming coverage for `fq_codel`. Important knobs are `limit`, `flows`, `memory_limit`, `target`, `interval`, `quantum`, `noecn`, `ce_threshold`, `drop_batch`, and replace/change/delete semantics, all validated via the full echoed qdisc summary. Dependencies: `nsPlugin`, with `scapyPlugin` for one live trim case. Integration role: canonical parser/echo coverage for Linux’s default AQM-like qdisc. Risks/study notes: tests encode defaults such as `flows 1024`, `memory_limit 32Mb`, and `drop_batch 64`; output-order changes or different unit formatting would be noisy here.
