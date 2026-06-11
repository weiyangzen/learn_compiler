# Research: sources/bpf-next/arch/sparc/include/asm/kprobes.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/kprobes.h`
- Purpose: sparc64 kprobes ABI and per-CPU bookkeeping.
- Key symbols/config: trap instruction encodings `BREAKPOINT_INSTRUCTION`/`_2`, `kprobe_opcode_t`, `MAX_INSN_SIZE`, `flush_insn_slot()`, `arch_specific_insn`, `prev_kprobe`, `kprobe_ctlblk`, and trap/fault entrypoints.
- Dependencies/integration: sits on top of SPARC trap instructions `ta 0x70/0x71`; used only under `CONFIG_KPROBES`.
- Risks/study notes: instruction emulation space is two 32-bit instructions max, so complex probed instructions likely need special handling elsewhere.
