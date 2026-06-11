# Research: sources/bpf-next/tools/perf/arch/x86/tests/insn-x86-dat-src.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/insn-x86-dat-src.c`
- Purpose: source-of-truth corpus for the `perf` x86 instruction decoder test. It is not normal runtime logic; it is a large inline-assembly fixture consumed by `gen-insn-x86-dat.awk` / `gen-insn-x86-dat.sh` to generate `insn-x86-dat-32.c` and `insn-x86-dat-64.c`.
- Important structure: `main()` contains two `rdtsc` marker instructions (`Start here` / `Stop here`) that delimit the byte range the awk script extracts. `Expecting: <op> <branch> <rel>` comments annotate selected control-flow instructions for downstream expected Intel PT classification.
- Configuration split: `#ifdef __x86_64__` provides distinct 64-bit and 32-bit corpora, including mode-specific encodings, operand sizes, addressing modes, and newer ISA forms such as AVX-512, AMX, CET, APX, REX2, MPX, Key Locker, PTWRITE, remote atomics, FP16, and FRED.
- Dependencies: tightly coupled to assembler support and to the generator scripts named in the header comment; also coupled to `insn-x86.c`, which includes the generated `.c` data tables.
- Integration role: expands decoder coverage by enumerating many opcode families, prefix interactions, memory forms, masking/broadcast decorators, and branch-classification corner cases. It is effectively ABI/binary-tooling test input for both `insn_decode()` and Intel PT instruction categorization.
- Risks: this file is extremely duplication-heavy and manually curated, so omissions, stale generated outputs, or assembler syntax drift are easy failure modes. The comments explicitly warn that edits require regenerating and committing the derived data files. Some cases are workarounds for toolchain limitations (`.byte` for `jmpabs`), which makes maintenance brittle.
- Study notes: read it as coverage inventory, not algorithmic code. The most meaningful parts are the marker comments, `Expecting:` annotations, and architecture-conditional deltas; the long instruction lists are there to exercise decoder tables and prefix parsing breadth.
