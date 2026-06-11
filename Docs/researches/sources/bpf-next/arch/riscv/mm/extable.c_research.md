# Research: sources/bpf-next/arch/riscv/mm/extable.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/extable.c`
- Purpose and integration: architecture exception-table fixup handlers for generic fixups, uaccess error+zeroing, and unaligned-load zero-padding.
- Key symbols/config/deps/risks: `fixup_exception()` dispatches on `ex->type`; register access is encoded by offsets in `ex->data`. Study `ex_handler_load_unaligned_zeropad()`: it reconstructs data by aligned host load plus shift, so the exception metadata contract must stay exact.
