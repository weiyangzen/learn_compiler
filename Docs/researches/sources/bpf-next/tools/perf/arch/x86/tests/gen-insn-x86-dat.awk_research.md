# Research: sources/bpf-next/tools/perf/arch/x86/tests/gen-insn-x86-dat.awk

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/gen-insn-x86-dat.awk`
**Purpose:** Converts `objdump -dSw` output into C test vectors for the x86 instruction-decoder test. **Key symbols/config:** toggles collection between `Start here` / `Stop here`; parses disassembly lines into byte arrays plus expected opcode/branch/relative metadata from `Expecting:` comments; emits initializer records for inclusion by `insn-x86.c`. **Dependencies/integration:** invoked by the companion shell script and depends on objdump output shape. **Risks/study notes:** parser is format-fragile by design; any objdump layout drift can break generation.
