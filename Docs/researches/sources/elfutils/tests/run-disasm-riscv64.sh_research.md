# Research: sources/elfutils/tests/run-disasm-riscv64.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-disasm-riscv64.sh`
- Purpose/integration: golden disassembly test for RISC-V64, comparing `objdump -d` against a prerecorded expectation. The unreachable block after `exit $?` documents how the object was generated from a dense list of 32-bit and compressed instruction encodings.
- Risks/study notes: test coverage is broad because the corpus contains many opcode forms, but maintenance relies on static binaries plus a static expectation file. The generator is informative only; runtime does not rebuild the corpus.
