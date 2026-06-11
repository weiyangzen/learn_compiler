# Research: sources/bpf-next/scripts/orc_hash.sh

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/orc_hash.sh`
Extracts ORC-related macro and struct definitions from stdin, hashes them with `sha1sum`, and prints a C macro initializer list. This is binary-tooling glue for ORC unwinder format versioning; risk is format fragility because the hash depends on exact preprocessed text shape.
