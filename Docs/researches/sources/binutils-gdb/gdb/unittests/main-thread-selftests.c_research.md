# Research: sources/binutils-gdb/gdb/unittests/main-thread-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/main-thread-selftests.c`
- Purpose: verifies `run_on_main_thread` from a worker thread by posting work and draining the event loop until completion.
- Important symbols: `done`, `set_done`, `run_tests`, `gdb_do_one_event`.
- Dependencies: `run-on-main-thread.h`, `gdbsupport/event-loop.h`, `gdbsupport/block-signals.h`, `gdbsupport/scope-exit.h`, `std::thread`, gated by `CXX_STD_THREAD`.
- Integration role: confirms cross-thread marshaling into GDB’s main-thread event loop and basic synchronization with a shared completion flag.
- Risks/study notes: the test would hang if scheduling/event-loop integration breaks; it only checks the success path and not ordering or repeated dispatch.
