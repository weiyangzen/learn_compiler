# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fifo.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fifo.json`
Purpose: coverage for `bfifo`, `pfifo`, and one `pfifo_head_drop` runtime regression. Important cases are default limits, explicit `limit`, maximum/invalid handles, unsupported args, replace/delete idempotency, `txqueuelen` interaction for `pfifo`, and packet drops when `pfifo_head_drop limit 0`. Dependencies: `nsPlugin`, plus live interface/address state for the head-drop ping case. Integration role: sanity suite for the simplest queue disciplines and handle parsing. Risks/study notes: output intentionally distinguishes bytes vs packets (`b` vs `p`); delete commands include kind names in some paths, so command-form variations are part of what is being exercised.
