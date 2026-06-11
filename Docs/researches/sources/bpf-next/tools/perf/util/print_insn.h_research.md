# Research: sources/bpf-next/tools/perf/util/print_insn.h

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/print_insn.h`
Header for instruction printing/disassembly helpers. It exports raw and assembly-format printers plus the low-level `fprintf_insn_asm()` entry point and one print option flag (`PRINT_INSN_IMM_HEX`). Integration role: keeps instruction formatting reusable across report/script/dump-style consumers. Study note: the interface depends on `u8`/`bool`/`uint64_t`-style types from surrounding headers, so include order matters.
