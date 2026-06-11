# Research: sources/bpf-next/arch/arm64/lib/kasan_sw_tags.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/kasan_sw_tags.S`
Assembly thunk `__hwasan_tag_mismatch` bridging a compiler-generated non-AAPCS call into the normal `kasan_tag_mismatch` C ABI. It saves/restores a custom register frame from a pre-built 256-byte stack layout and preserves shadow-call-stack constraints conditionally. Integration is tag-based KASAN reporting; risk is entirely ABI/layout sensitivity.
