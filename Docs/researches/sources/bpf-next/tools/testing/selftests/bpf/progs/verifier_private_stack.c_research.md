# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_private_stack.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_private_stack.c`
Architecture-gated JIT and verifier tests for private per-program stacks, nested stack-depth accounting, callbacks, exceptions via `bpf_throw()`, async timer callbacks, and max-depth calculation. Important symbols are the `array` map with `bpf_timer`, `subprog1/subprog2`, timer callbacks, and many `__jited`/`__msg` expectations proving private-stack frame selection and cumulative depth math. Integration role is combined verifier/JIT/runtime ABI coverage for private stack support; the risk surface is large because exceptions, callbacks, and nested calls all stress the same stack accounting machinery.
