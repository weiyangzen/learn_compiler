# Research: sources/bpf-next/tools/testing/selftests/bpf/flow_dissector_load.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/flow_dissector_load.h`
- Purpose: inline helper for loading a flow-dissector BPF object, selecting the main program, and populating a prog-array map with the remaining programs.
- Important symbols: `bpf_flow_load()`, parameters `path`, `prog_name`, `map_name`, `keys_map_name`, and outputs `prog_fd`, `keys_fd`.
- Dependencies/integration: uses libbpf/test helper APIs such as `bpf_prog_test_load()`, object traversal, and map updates.
- Risks/study notes: return codes are mostly plain `-1` on lookup failures, so error provenance is not very rich. The helper assumes the extra programs in the object should all be inserted into the jump table sequentially.
