# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_gotol.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_gotol.c`
- Purpose: tests `gotol` long-jump instruction support where compiler/JIT expose it.
- Important symbols/config: gated by `CAN_USE_GOTOL`; `gotol_small_imm` exercises structured local jumps, `gotol_large_imm` stresses very large jump distances; fallback `dummy_test()` is used otherwise.
- Dependencies/integration: one test uses `bpf_ktime_get_ns`; success expectations differ for unprivileged mode on the large-immediate case.
- Risks/study notes: mostly an ISA/toolchain capability test. If the gate is off, the file intentionally stops being meaningful and just preserves harness shape.
