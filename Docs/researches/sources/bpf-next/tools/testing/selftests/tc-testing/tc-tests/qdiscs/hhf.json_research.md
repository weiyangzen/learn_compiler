# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/hhf.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/hhf.json`
Purpose: option matrix and limit trimming for `hhf`. Important knobs are `limit`, `quantum`, `reset_timeout`, `admit_bytes`, `evict_timeout`, `non_hh_weight`, plus the fixed heavy-hitter defaults (`hh_limit 2048` etc.) in output; one trim test shrinks a populated queue from 10 to 1. Dependencies: `nsPlugin`, with `scapyPlugin` for trimming. Integration role: user-space ABI coverage for HHF configuration and queue resizing. Risks/study notes: class-show expects no `class hhf` output, so HHF is treated purely as a qdisc object here.
