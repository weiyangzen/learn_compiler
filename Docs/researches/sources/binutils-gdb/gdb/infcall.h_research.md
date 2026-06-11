# Research: sources/binutils-gdb/gdb/infcall.h

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/infcall.h`
- Purpose: public interface for inferior function-call support.
- Important symbols/configuration: `find_function_addr`, `call_function_by_hand`, `call_function_by_hand_dummy`, and `error_call_unknown_return_type`.
- Dependencies: depends on dummy-frame types and `gdb::array_view` for argument passing.
- Integration role: exposes the generic infcall entry points used by architecture code like `ia64_push_dummy_call` consumers and other expression-evaluation paths.
- The contract explicitly allows `find_function_addr` to resolve GNU ifuncs and to return both function and return types when discoverable.
- Risks/study notes: the header is small, but its API sits on top of complex side effects in `infcall.c`; callers need to expect inferior execution, breakpoint insertion, and possible non-local errors.
