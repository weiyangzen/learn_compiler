# Research: sources/bpf-next/arch/xtensa/lib/bswapdi2.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/bswapdi2.S`
- Purpose: 64-bit byte-swap helper `__bswapdi2`.
- Key symbols/config: uses `ssai 8`, `srli`, and repeated `src` to reverse byte order of each 32-bit half, then swaps halves.
- Dependencies/integration: exported compiler helper.
- Risks/study notes: compact but opaque; reading it alongside `bswapsi2.S` clarifies the repeated `src` pattern.
