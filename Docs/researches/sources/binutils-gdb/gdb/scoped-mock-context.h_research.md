# Research: sources/binutils-gdb/gdb/scoped-mock-context.h

Source group: `group-000352-56abfb9a5d5b`
Grouped report: `Docs/researches/groups/group-000352-56abfb9a5d5b_research.md`

## `sources/binutils-gdb/gdb/scoped-mock-context.h`
- Purpose: selftest-only RAII helper that creates a temporary inferior/thread/program-space context with a mock process-stratum target.
- Important symbols:
  - `selftests::scoped_mock_context<Target>` template.
  - Members are ordered deliberately: `mock_target`, `mock_ptid`, `mock_pspace`, `mock_inferior`, `mock_thread`, then `restore_pspace_thread`.
  - Constructor inserts the mock inferior into `inferior_list`, associates thread/PTID mappings, sets architecture and address/program spaces, switches current inferior, pushes the target, then switches current thread.
  - Destructor erases the inferior from `inferior_list` and pops all targets at or above `process_stratum`.
- Dependencies and integration role:
  - Uses `inferior.h`, `gdbthread.h`, `progspace.h`, and `progspace-and-thread.h`.
  - Compiled only under `GDB_SELF_TEST`.
  - Supports tests that need realistic register/thread/inferior context without a live process.
- Risks and study notes:
  - The template assumes `Target::stratum()` returns `process_stratum`; this is enforced with `gdb_assert`.
  - Lifetime ordering is critical; the comment is not decorative. The mock thread/inferior/program space relationships rely on member destruction order and on `scoped_restore_current_pspace_and_thread` restoring prior globals.
  - This helper mutates global inferior/thread state, so tests using it must remain disciplined about nested/mock context interactions.
