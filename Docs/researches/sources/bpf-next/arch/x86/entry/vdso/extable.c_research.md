# Research: sources/bpf-next/arch/x86/entry/vdso/extable.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/extable.c`
- Purpose and key symbols: kernel-side vDSO exception fixup walker; `fixup_vdso_exception` searches the vDSO exception table for a faulting IP and rewrites registers to a fixup handler.
- Dependencies, integration, risks, study notes: relies on `current->mm->context.vdso_image`, relative exception-table entries, and trap metadata; explicitly refuses `#DB/#BP` fixups due to SGX ambiguity, which is an important semantic boundary.
