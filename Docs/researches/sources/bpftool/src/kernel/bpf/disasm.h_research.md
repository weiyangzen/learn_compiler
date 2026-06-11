# Research: sources/bpftool/src/kernel/bpf/disasm.h

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/kernel/bpf/disasm.h`
- Purpose: header for the internal eBPF instruction disassembler.
- Important symbols/config: exports string tables, `func_id_name()`, callback typedefs, `struct bpf_insn_cbs`, and `print_bpf_insn()`. The callback design lets callers inject address/name/imm resolution without modifying core formatting logic.
- Dependencies/integration: usable both inside and outside kernel builds via `#ifndef __KERNEL__` guards around libc includes; included by user-space bpftool code in this subset.
- Risks/study notes: the interface is intentionally low-level and callback-driven, so correct output quality depends on callers wiring `cb_call`/`cb_imm` consistently; exported tables expose internal formatting choices as de facto shared state.
