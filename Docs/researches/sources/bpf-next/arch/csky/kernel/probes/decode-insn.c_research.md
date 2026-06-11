# Research: sources/bpf-next/arch/csky/kernel/probes/decode-insn.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/probes/decode-insn.c`
Instruction decoder for probeable control-flow/constant-load/pop instructions. `csky_probe_decode_insn` reads a little-endian instruction word and maps recognized opcodes to simulation handlers via `CSKY_INSN_SET_SIMULATE`, otherwise returning `INSN_GOOD`. Integration is shared by kprobes and uprobes; risk is that unrecognized instructions fall through as slot-stepped instructions, so decoder coverage matters.
