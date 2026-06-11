# Research: sources/bpf-next/arch/um/include/shared/os.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/os.h`
- Purpose: the main host OS abstraction layer for UML.
- Important symbols: `CATCH_EINTR`, `struct uml_stat`, `struct openflags` and `of_*()` builders, plus a very large set of file/socket/process/memory/signal/timer/epoll/helper-thread/SMP APIs.
- Dependencies/integration: nearly every user-side UML component depends on this header.
- Risks/study notes: this is effectively UML’s host ABI; subtle semantics like close-on-exec, async FD handling, signal tracing, and time-travel support live behind these declarations.
