# Research: sources/bpf-next/arch/arm64/kernel/probes/kprobes_trampoline.S

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/probes/kprobes_trampoline.S`
Purpose: minimal kretprobe trampoline that always traps via `brk #KRETPROBES_BRK_IMM`. Integration: return addresses are rewritten to this symbol and resolved in `kretprobe_brk_handler()`. Study note: no fallthrough execution is intended; `ASM_BUG()` documents that any continuation is fatal.
