# Research: sources/bpf-next/tools/perf/arch/x86/tests/gen-insn-x86-dat.sh

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/gen-insn-x86-dat.sh`
**Purpose:** Regenerates 32-bit and 64-bit x86 instruction-decoder test data. **Key symbols/config:** requires `uname -m == x86_64`; compiles `insn-x86-dat-src.c` with `gcc` (native and `-m32`), runs `objdump -dSw | awk -f gen-insn-x86-dat.awk`, writes `insn-x86-dat-{64,32}.c`, and warns via trap if binutils may be too old. **Dependencies/integration:** build-time maintenance script for the x86 decoder tests. **Risks/study notes:** requires 32-bit toolchain support and objdump behavior compatible with the AWK parser.
