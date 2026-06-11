# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/direct_value_access.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/direct_value_access.c`
- Purpose: verifier tests for direct map-value pointer loads via `BPF_PSEUDO_MAP_VALUE`.
- Important symbols/config: positive/negative cases vary pseudo-offsets, access sizes, alignment, small vs 48-byte maps, and raw malformed `LD_IMM64` encodings. Several cases show legal “one-past-base then negative offset” patterns and invalid out-of-range pseudo offsets.
- Dependencies/integration: relies on harness map fixups like `.fixup_map_array_48b` and `.fixup_map_array_small`.
- Risks: direct value access rules are subtle: legality depends on pseudo-offset plus actual access offset/size, not just final effective address intuition. Raw pseudo encoding tests also validate loader-side instruction form rules.
- Study notes: strong reference for map-value direct addressing semantics and verifier diagnostics.
