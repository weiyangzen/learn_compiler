# Research: sources/bpf-next/include/asm-generic/kprobes.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/kprobes.h`
- Purpose: generic metadata and attributes for kprobe blacklisting and low-level no-probe code.
- Key symbols/config: `NOKPROBE_SYMBOL`, `__kprobes`, `nokprobe_inline`; active under `CONFIG_KPROBES`.
- Dependencies/integration: emits `_kprobe_blacklist` section entries consumed by kprobes core.
- Risks/study notes: section-based blacklist is address-sensitive; comments note very low-level functions should opt out explicitly.
