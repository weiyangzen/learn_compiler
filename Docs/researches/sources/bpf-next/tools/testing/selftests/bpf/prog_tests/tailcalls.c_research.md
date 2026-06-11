# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tailcalls.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tailcalls.c`
- Purpose: large regression suite for tail calls, covering direct/indirect patching, count-limit semantics, bpf2bpf interactions, fentry/fexit tracing, freplace restrictions, hierarchy/recursion cases, concurrent prog-array updates, and sleepable tailcall compatibility.
- Important symbols: `test_tailcall_1..6` cover classic object-file cases; `test_tailcall_count()` and `test_tailcall_hierarchy_count()` inspect `.bss` counters to verify exact tailcall counts; `test_tailcall_poke()` stresses prog-array updates during load through a pinned shared map; `test_tailcall_sleepable()` verifies sleepable/non-sleepable map-sharing constraints.
- Dependencies: many raw `.bpf.o` files plus multiple generated skeletons (`tailcall_poke`, hierarchy, freplace, sleepable, etc.), `pkt_v4`, uprobes, trace attach APIs, filesystem pinning at `/sys/fs/bpf/jmp_table`, pthreads.
- Integration role: this is one of the main selftest harnesses for the tailcall subsystem, mixing verifier, loader, JIT patching, runtime return values, and counter introspection.
- Risks/study notes: very stateful and broad; some tests mutate pinned global BPF FS paths and assume cleanup; several sections rely on exact counter values like `33`, `34`, `68`, `70`, `31`, making them sensitive to instrumentation changes.
