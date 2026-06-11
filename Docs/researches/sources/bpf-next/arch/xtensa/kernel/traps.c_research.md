# Research: sources/bpf-next/arch/xtensa/kernel/traps.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/traps.c`
- Purpose: C-side exception/interrupt dispatch setup and default handlers for illegal instruction, page fault forwarding, debug, coprocessor, NMI, and fatal trap reporting.
- Key symbols/config: `dispatch_init_table[]` maps `EXCCAUSE_*` to fast assembly handlers and/or C handlers; `trap_init()` populates per-CPU `exc_table` dispatch arrays. `die()`, `show_regs()`, `show_stack()`, and `show_trace()` are the main fatal diagnostics.
- Dependencies/integration: tightly coupled to `vectors.S`, per-CPU exception/debug tables, hw breakpoint code, coprocessor management, and page fault handler `do_page_fault()`.
- Risks/study notes: correctness depends on consistent cause numbering and fast-handler contracts. `check_div0()` recognizes `"DIV0"` bytes emitted by software division helpers, which is a non-obvious cross-file ABI between libgcc-style assembly and trap handling.
