# Research: sources/elfutils/tests/run-disasm-x86.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-disasm-x86.sh`
- Purpose/integration: x86 32-bit disassembly regression, enabled on `x86_64` and `i?86`. It compiles `testfile44.S` with `${CC} -m32` and compares objdump output to a golden file.
- Risks/study notes: sensitive to 32-bit multilib availability and skipped on non-x86 hosts. Like the x86-64 variant, it validates assembler/decoder agreement for a live-built object.
