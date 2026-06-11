# Research: sources/bpf-next/kernel/bpf/disasm.h

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/disasm.h`
- Purpose: public interface for the local BPF disassembler/printer.
- Important symbols: `func_id_name()`, `bpf_insn_print_t`, `bpf_insn_revmap_call_t`, `bpf_insn_print_imm_t`, `struct bpf_insn_cbs`, `print_bpf_insn()`.
- Dependencies: kernel builds use kernel headers; non-kernel builds also pull in `stdio.h` and `string.h`, so the interface is usable from tools-side code too.
- Integration role: caller supplies print and optional reverse-mapping callbacks through `bpf_insn_cbs`; `disasm.c` implements the behavior.
- Risks: callbacks must match expected semantics; `cb_print` is effectively required.
- Study notes: the header is intentionally small and decouples decoding from output destination and symbol resolution.
