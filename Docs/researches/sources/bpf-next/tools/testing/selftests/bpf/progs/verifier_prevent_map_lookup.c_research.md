# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_prevent_map_lookup.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_prevent_map_lookup.c`
Two negative tests ensuring `bpf_map_lookup_elem()` rejects unsupported map types. Important symbols are `map_stacktrace` and `map_prog2_socket`, with expected failures for stack-trace and prog-array maps being passed as lookup targets. Integration role is helper-API policy coverage, preventing accidental generic lookup support on special map types.
