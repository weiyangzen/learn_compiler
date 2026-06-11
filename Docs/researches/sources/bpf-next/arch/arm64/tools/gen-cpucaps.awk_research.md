# Research: sources/bpf-next/arch/arm64/tools/gen-cpucaps.awk

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/tools/gen-cpucaps.awk`
- Purpose: converts a plain `cpucaps` list into `ARM64_*` numeric defines plus `ARM64_NCAPS`.
- Key symbols: `fatal()`, `cap_num`, strict `/^[vA-Z0-9_]+$/` line matcher.
- Dependencies/integration: used by the ARM64 tools Makefile to build `cpucap-defs.h`.
- Risks: intentionally rejects anything except bare identifiers; malformed input aborts generation.
- Study notes: numbering is positional, so input ordering is ABI-like for internal capability indices.
