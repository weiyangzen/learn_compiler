# Research: sources/elfutils/libdwfl/linux-core-attach.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/linux-core-attach.c`
- Purpose: attach libdwfl thread/unwind state to an ELF core file by reading PT_NOTE thread records and PT_LOAD memory contents.
- Important symbols/config: `dwfl_core_file_attach`, `core_memory_read`, `core_next_thread`, `core_set_initial_registers`, `core_thread_callbacks`, `NT_PRSTATUS`, `NT_PRPSINFO`, `NT_ARM_PAC_MASK`.
- Dependencies: libelf note/phdr APIs, `Ebl` core-note decoding (`ebl_core_note`), `dwfl_attach_state`, internal frame/register helpers.
- Integration role: provides a `Dwfl_Thread_Callbacks` implementation for core-backed unwinding, including process memory reads and initial register population.
- Risks/study notes: note parsing trusts backend note descriptors heavily; only recognized notes contribute state; AArch64 PAC mask handling is layered on top of generic core-note parsing.
