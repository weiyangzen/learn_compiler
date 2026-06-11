# Research: sources/elfutils/tests/run-disasm-bpf.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-disasm-bpf.sh`
- Purpose/integration: golden disassembly regression for a BPF object. The comments document how the object was synthesized by emitting every opcode byte sequence and patching `e_machine` to `0xf7`, then `objdump -d` output is compared with a recorded expectation file.
- Risks/study notes: only the prepared corpus is tested; the generator is documentation, not runtime logic. This is primarily a decoder/output stability test for the BPF backend.
