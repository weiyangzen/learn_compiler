# Research: sources/bpf-next/scripts/kconfig/streamline_config.pl

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/streamline_config.pl`
Purpose: generate a reduced kernel config that keeps only modules currently needed/loaded, while preserving dependency/select closure. Key symbols/functions: `read_config()`, `read_kconfig()`, `convert_vars()`, `parse_config_depends()`, `parse_config_selects()`, `loop_depend()`, `loop_select()`. Dependencies: Perl core modules, `find`, `lsmod`, config sources, Kconfig/Makefile parsing, optional `LSMOD`, `LMC_KEEP`, `LOCALMODCONFIG_DEBUG`. Integration role: standalone developer tool backing localmodconfig/localyesconfig-style workflows by correlating loaded modules to `obj-$(CONFIG_...)` and Kconfig dependency/select graphs. Risks/study notes: its parsers are heuristic, not full Kconfig/Kbuild parsers; it intentionally over-approximates dependency tokens and can miss complex Make/Kconfig constructs, so warnings/default handling are important.
