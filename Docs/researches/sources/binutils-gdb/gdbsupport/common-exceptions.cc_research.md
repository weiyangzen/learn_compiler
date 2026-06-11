# Research: sources/binutils-gdb/gdbsupport/common-exceptions.cc

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/common-exceptions.cc`
- Purpose: implements GDB’s exception machinery in both C++-exception and setjmp/longjmp forms.
- Important symbols: catcher state machine (`catcher_state`, `catcher_action`), global `catchers`, `exceptions_state_mc_*`, `throw_exception_sjlj`, `throw_exception`, `throw_verror`, `throw_vquit`, `throw_error`, `throw_quit`, `throw_forced_quit`.
- Dependencies: `common-exceptions.h`, `internal_error`, `std::forward_list`.
- Integration role: core error/quit propagation layer used across GDB and gdbserver, including special handling for library boundaries where C++ exceptions cannot be used.
- Risks/study notes: state machine correctness is subtle; SJLJ paths rely on global catcher stack discipline; reason-to-exception-type mapping is explicit and limited.
