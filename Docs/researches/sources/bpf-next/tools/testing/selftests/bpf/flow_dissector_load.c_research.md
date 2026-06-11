# Research: sources/bpf-next/tools/testing/selftests/bpf/flow_dissector_load.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/flow_dissector_load.c`
- Purpose: small CLI utility to attach or detach a BPF flow-dissector program and pin/unpin its object.
- Important symbols: global config vars `cfg_*`, `load_and_attach_program()`, `detach_program()`, `parse_opts()`, and `main()`.
- Dependencies/integration: uses `flow_dissector_load.h`, libbpf strict mode, `bpf_prog_attach()` / `bpf_prog_detach()`, and `bpf_object__pin()`.
- Risks/study notes: detach unpins by shelling out to `rm -r`, which is simple but crude. CLI enforces mutually exclusive attach/detach and requires both path and section name when attaching.
