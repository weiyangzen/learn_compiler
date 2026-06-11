# Research: sources/bpf-next/arch/riscv/kernel/probes/decode-insn.h

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/decode-insn.h`
- Purpose: interface for probe instruction decoding.
- Important symbols: `enum probe_insn`, `riscv_probe_decode_insn()`.
- Dependencies: `probe_opcode_t`, `arch_probe_insn`.
- Integration role: shared contract between kprobe prep and the decoder.
- Risks: none local.
- Study notes: `INSN_GOOD_NO_SLOT` means “supported, but simulate instead of executing in slot.”
