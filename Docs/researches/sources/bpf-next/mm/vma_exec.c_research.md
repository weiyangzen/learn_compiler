# Research: sources/bpf-next/mm/vma_exec.c

Source group: `group-004020-e47d0b5e8dfb`
Grouped report: `Docs/researches/groups/group-004020-e47d0b5e8dfb_research.md`

## `sources/bpf-next/mm/vma_exec.c`
- Purpose: exec-specific VMA routines that are intentionally separated from generic VMA logic: temporary initial stack VMA creation and downward relocation of that VMA during exec setup.
- Important symbols: `relocate_vma_down()` expands a VMA to cover old+new ranges, moves page tables with `move_page_tables()`, frees obsolete PGD ranges, then shrinks the VMA to the relocated range; `create_init_stack_vma()` allocates a one-page anonymous stack VMA at `STACK_TOP_MAX` with `VM_STACK_INCOMPLETE_SETUP`.
- Dependencies/integration: uses generic VMA expansion/shrink helpers from `vma.c`, KSM exec hooks (`ksm_execve`, `ksm_exit`), MMU gather/free paths, and `insert_vm_struct()` to install the temporary stack mapping.
- Risks: `relocate_vma_down()` explicitly says failure after page-table movement may leave a mess that process cleanup must later remove. It assumes no intervening VMAs in the relocation gap and is not a general-purpose relocation primitive.
- Study notes: this code exists for early `execve()` stack establishment only. The intended sequence is `create_init_stack_vma()` first, then later relocation once final stack placement is known.
