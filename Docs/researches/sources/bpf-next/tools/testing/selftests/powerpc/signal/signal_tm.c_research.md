# Research: sources/bpf-next/tools/testing/selftests/powerpc/signal/signal_tm.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/signal/signal_tm.c`
Purpose: TM-aware version of the self-signal delivery test. It invokes `tm_signal_self()`, verifies the signal handler is not entered with an active transaction (`tcheck_active()`), and tolerates rare early aborts where `ret` remains `0xdead`. Dependencies: `signal.S`, `../tm/tm.h`, HTM availability, and signal APIs. Integration role: validates that signals sent from suspended transactional context are delivered and that kernel TM cleanup semantics are correct. Risks/study notes: the test explicitly accepts lack of forward progress for some iterations and relies on `alarm()` to bound pathological retry behavior.
