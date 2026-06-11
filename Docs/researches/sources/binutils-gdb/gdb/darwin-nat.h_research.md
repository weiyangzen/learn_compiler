# Research: sources/binutils-gdb/gdb/darwin-nat.h

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/darwin-nat.h`
Purpose: shared Darwin-native target definitions. Core types are `darwin_exception_msg`, `darwin_thread_info` (per-thread Mach port/state/single-step/signal bookkeeping), `darwin_exception_info` (saved exception-port configuration), `darwin_inferior` (task, notify port, pending messages, ptrace mode, suspend flag, thread vector), and class `darwin_nat_target` with its overridden target hooks. Dependencies include `inf-child.h`, Mach headers, and GDB thread/inferior private-info infrastructure. Integration role: contract between `darwin-nat.c`, `darwin-nat-info.c`, and platform-specific Darwin register/OSABI code. Risk/study note: `darwin_exception_msg::ex_data` has fixed size 2 while decoder copies `data_count` elements into per-thread storage in `event`; safe use depends on Mach exception message shapes expected by this target.
