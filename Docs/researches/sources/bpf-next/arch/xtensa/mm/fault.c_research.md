# Research: sources/bpf-next/arch/xtensa/mm/fault.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/mm/fault.c`
- Purpose: Xtensa page fault handler and kernel bad-fault escalation logic.
- Key symbols/config: `do_page_fault()` classifies write/exec faults from `EXCCAUSE`, supports vmalloc faults by syncing top-level kernel mappings into the current `mm`, and forwards to `handle_mm_fault()`. `bad_page_fault()` first consults exception tables before oopsing.
- Dependencies/integration: trap handlers call into this on MMU exceptions; uses generic Linux fault helpers, perf fault accounting, and Xtensa exception-table fixups.
- Risks/study notes: `vmalloc_fault()` is kernel-only and copies only upper-level entries, assuming reference mappings live in `init_mm`. Fault classification is architecture-specific, especially mapping store/fetch cache-attribute causes onto Linux write/exec access types.
