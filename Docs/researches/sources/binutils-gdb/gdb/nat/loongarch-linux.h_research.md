# Research: sources/binutils-gdb/gdb/nat/loongarch-linux.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/loongarch-linux.h`
- Purpose: public declarations for LoongArch Linux thread-resume/new-thread/delete-thread hooks.
- Important symbols/configuration: function declarations for `loongarch_linux_prepare_to_resume`, `loongarch_linux_new_thread`, `loongarch_linux_delete_thread`.
- Dependencies/integration: includes `gdb_proc_service.h` and is meant to be called by the Linux native target’s LWP management.
- Risks/study notes: this header is contract-only; correctness depends on callers invoking the hooks at the right lifecycle points.
