# Research: sources/bpftrace/tests/mocks.h

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/mocks.h`
- Purpose: declarations for the shared test doubles used across the bpftrace test suite.
- Important symbols: `MockKernelInfo`, `MockUserInfo`, `MockBpfMap`, `MockBPFtrace`, `MockBPFfeature`, `MockChildProc`, `MockProcMon`, plus helper factories like `get_mock_bpftrace()` and `get_mock_function_info()`.
- Dependencies: frontend/runtime headers (`attachpoint_passes.h`, `bpftrace.h`, `probe_matcher.h`, `symbols/*`, `util/result.h`, `gmock`).
- Integration role: defines the seam between unit tests and heavyweight runtime/kernel dependencies, including attach behavior, PID-namespace behavior, and map collection APIs.
- Risks/study notes: `MockBPFtrace::resolve_uname()` contains special parsing behavior for synthetic symbol names; `mock_in_init_pid_ns` flips namespace behavior for portability/PID tests; `create_bpftrace()` is marked deprecated, signaling ongoing refactoring away from the “mega-BPFtrace” object.
