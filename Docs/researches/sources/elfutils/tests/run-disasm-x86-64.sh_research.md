# Research: sources/elfutils/tests/run-disasm-x86-64.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-disasm-x86-64.sh`
- Purpose/integration: host-gated x86-64 disassembly regression. On `uname -m == x86_64`, it compiles `testfile45.S` with `${CC} -m64` and checks `objdump -d` output against `testfile45.expect`.
- Risks/study notes: coverage depends on host architecture and toolchain support. It tests integrated assembly + disassembly behavior, not just decoding of a fixed binary.
