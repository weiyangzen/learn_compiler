# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-arm64.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-arm64.c`
Purpose: ARM64 architecture descriptor with instruction classification and a custom parser for move-like operands carrying target symbols.

Important symbols/configuration: `struct arch_arm64`, `arm64_mov__parse`, `arm64_mov_ops`, `arm64__associate_instruction_ops`, and `arch__new_arm64()`. It recognizes branches/calls/returns via regex/string checks and otherwise falls back to the move parser.

Dependencies/integration: plugs into generic `ins_ops` parsing/rendering (`mov__scnprintf`, `jump_ops`, `call_ops`, `ret_ops`).

Risks: `arm64_mov__parse()` mutates the raw operand string temporarily and relies on exact textual patterns like `...,<symbol>`; misformatted objdump output will fail parsing.

Study notes: this file is more interesting than the other arch stubs because it extracts symbolic target metadata.
