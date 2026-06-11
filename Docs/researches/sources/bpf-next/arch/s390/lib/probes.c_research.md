# Research: sources/bpf-next/arch/s390/lib/probes.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/probes.c`
- Purpose: shared helper logic for kprobes and uprobes instruction validation/fixup on s390.
- Important symbols: `probe_is_prohibited_opcode()` rejects instructions unsafe for probing; `probe_get_fixup_type()` classifies branch/return semantics for post-single-step recovery; `probe_is_insn_relative_long()` detects RIL-b/RIL-c style instructions that need modification.
- Dependencies: s390 instruction decoder helpers from `asm/dis.h` and probe definitions from `asm/kprobes.h`.
- Integration role: forms the policy layer that decides where probes may be placed and how execution state must be repaired afterward.
- Risks: instruction tables are hard-coded by opcode. Architectural additions require updating these classifiers or probes may become unsafe or unsupported.
- Study notes: this file is the architectural reason behind several selftests in `test_kprobes*`.
