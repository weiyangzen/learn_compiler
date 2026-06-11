# Research: sources/bpftrace/tests/async_action.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/async_action.cpp`
- Purpose: unit-tests async userspace handlers for deferred actions such as `join`, `time`, `runtime_error`, `syscall`, `cat`, `printf`, and non-map printing.
- Key symbols: `AsyncActionTest` fixture wires `MockBPFtrace`, `output::TextOutput`, and `AsyncHandlers`; helper templates `build_each_field`, `build_fields`, and `handler_proxy` synthesize `Field` metadata and packed `OpaqueValue` payloads that mirror runtime async-event encoding.
- Integration/risk/study notes: this sits at the boundary between BPF-side event layout and userspace formatting/execution. Important risks covered are safe-mode rejection, `strftime` failure handling, helper-runtime warning text, and format-string argument packing; the field builder only supports strings and integral types, so test coverage is intentionally narrow.
