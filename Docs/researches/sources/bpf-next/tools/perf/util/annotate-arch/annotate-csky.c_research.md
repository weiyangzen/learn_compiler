# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-csky.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-csky.c`
Purpose: C-SKY architecture-specific instruction classification for annotation.

Important symbols/configuration: `csky__associate_ins_ops()` maps a hardcoded mnemonic set to `jump_ops`, `call_ops`, or `ret_ops`; `arch__new_csky()` fills the `struct arch`.

Dependencies/integration: used by disassembly annotation for C-SKY binaries.

Risks: mnemonic coverage is manual and incomplete by construction.

Study notes: unlike ARM/ARM64, no regex or operand parser, just string equality checks.
