# Research: sources/bpftrace/src/bpffeature.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpffeature.h`
- Purpose: declares kernel capability detection API and cached feature flags.
- Important symbols: macro `DEFINE_HELPER_TEST`, classes `BPFnofeature` and `BPFfeature`.
- Dependencies: libbpf/BPF types and `BTF`.
- Integration role: single capability object shared across attach/codegen decisions.
- Risks: object is intentionally non-copyable/non-movable to avoid duplicated cache state and accidental ownership confusion.
