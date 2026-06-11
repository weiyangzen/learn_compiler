# Research: sources/bpf-next/arch/riscv/kernel/probes/decode-insn.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/decode-insn.c`
- Purpose: classifies probe target instructions as rejected, simulated, or slot-executable for kprobes.
- Important symbols: `riscv_probe_decode_insn()`.
- Dependencies: instruction classification macros from local headers, simulation handlers.
- Integration role: first-stage decoder used when preparing a kprobe.
- Risks: unsupported instruction classes are hard rejected; several compressed instructions are still marked rejected with TODO comments.
- Study notes: branches/jumps/`auipc` are simulated rather than executed from a copied slot.
