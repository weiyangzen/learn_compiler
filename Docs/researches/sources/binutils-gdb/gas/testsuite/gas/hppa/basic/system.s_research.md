# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/system.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/system.s`
- Purpose: Basic system-instruction syntax coverage for PA-RISC 1.1.
- Important symbols/configuration: `.level 1.1`; covers privileged/system ops such as `break`, `rfi`, `rfir`, `ssm`, `rsm`, `mtsm`, `ldsid`, `mtsp`, `mtctl`, `mfsp`, `mfctl`, `sync`, `syncdma`, `diag`, probe instructions, `lpa`, `lci`, and TLB insert/purge forms.
- Dependencies/integration: Validates register classes (`%sr*`, `%cr*`) and system-op operand parsing in GAS.
- Risks/study notes: This is syntax-only coverage; correctness depends on backend acceptance of control/space register operand forms.
