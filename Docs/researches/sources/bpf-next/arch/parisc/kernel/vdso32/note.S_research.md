# Research: sources/bpf-next/arch/parisc/kernel/vdso32/note.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso32/note.S`
- Purpose/integration: Emits PT_NOTE payload in the vDSO, currently a kernel-version note.
- Key symbols/deps/risks/study notes: the `ASM_ELF_NOTE_BEGIN/END` macros create `.note.kernel-version` with `UTS_SYSNAME` and `LINUX_VERSION_CODE`. This is metadata-only; ABI impact is limited to userland tools that inspect vDSO notes.
