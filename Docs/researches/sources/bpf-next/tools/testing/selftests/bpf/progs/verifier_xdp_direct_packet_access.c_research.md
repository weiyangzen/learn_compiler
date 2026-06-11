# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_xdp_direct_packet_access.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_xdp_direct_packet_access.c`
- Purpose: huge relational test matrix for XDP direct packet access proofs under every comparison form between derived packet pointers and `data_end`/`data_meta`.
- Key symbols: dozens of nearly systematic `good_access`/`bad_access` programs varying comparator (`>`, `>=`, `<`, `<=`), pointer pair (`data`, `data_end`, `data_meta`), and corner offsets.
- Dependencies/integration: pure inline-asm XDP programs using context offsets; `BPF_F_ANY_ALIGNMENT` is common to focus on bounds logic, not alignment.
- Risks/study notes: very sensitive to verifier range-analysis semantics and message wording; best studied as a generated matrix of boundary conditions, not as distinct business logic.
