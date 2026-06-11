# Research: sources/bpf-next/tools/testing/ktest/examples/bootconfigs/verify-functiongraph.sh

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/ktest/examples/bootconfigs/verify-functiongraph.sh`
- Purpose: verify a smaller function-graph tracing bootconfig scenario.
- Important symbols: same helper pattern as sibling script; checks `tracing_on`, `current_tracer`, start/end kprobe events and triggers.
- Dependencies: tracing fs and standard shell tools.
- Integration role: example-specific validator for function_graph boot tracing setup.
- Risks: assumes kprobe event text formatting and event naming remain stable.
- Study notes: this script focuses on “trace on at start event, trace off at end event” behavior.
