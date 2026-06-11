# Research: sources/bpf-next/scripts/kconfig/tests/err_recursive_dep/Kconfig

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/err_recursive_dep/Kconfig`
Purpose: negative fixture covering several recursive dependency forms. Key configuration: self-depends `A`, self-select `B`, mutual depends `C1/C2`, depends+select `D1/D2`, depends+imply `E1/E2`, default/property cycle `F1/F2`, and menu-content cycle `G`. Dependencies: recursive dependency detection in `symbol.c`. Integration role: broad adversarial corpus for cycle diagnostics. Risks/study notes: each block maps cleanly to a distinct recursion path (`dir_dep`, `rev_dep`, `implied`, property expr, menu visibility).
