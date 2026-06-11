# Research: sources/binutils-gdb/gas/testsuite/gas/i386/evex-only.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-only.s`
- Purpose: verifies that some instructions with memory operands do not require an explicit `{evex}` prefix even when encoded as EVEX.
- Important symbols/config: `_start`; only a small set of shift instructions (`vpsrlw`, `vpsraw`, `vpsllw`, `vpsrad`, `vpsraq`, `vpsrldq`, `vpslldq`, `vpsrld`, `vpslld`, `vpsrlq`, `vpsllq`) in AT&T syntax.
- Dependencies/integration: exercises instruction-selection policy in GAS, especially EVEX-vs-legacy/VEX choice when memory operands are present.
- Risks/study notes: concise but intentionally narrow; it tests acceptance, not the full matrix of register widths or masking features.
