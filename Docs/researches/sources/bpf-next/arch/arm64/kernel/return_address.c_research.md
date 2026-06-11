# Research: sources/bpf-next/arch/arm64/kernel/return_address.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/return_address.c`
Purpose: implementation of `return_address(level)` using generic arm64 stack walking. Key symbols: `save_return_addr()`, `return_address()`, and `NOKPROBE_SYMBOL` markers. Dependencies: `arch_stack_walk()`, current task context, and export/ftrace/kprobe headers. Integration: provides a common helper for subsystems needing caller PCs without direct frame-pointer access. Risks/study notes: `level + 2` skips the helper itself and its caller; probe exclusion is necessary because recursion through stack walking would be unsafe.
