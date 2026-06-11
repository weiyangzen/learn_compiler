# Research: sources/binutils-gdb/libbacktrace/allocfail.sh

Source group: `group-000508-9c2c02494b73`
Grouped report: `Docs/researches/groups/group-000508-9c2c02494b73_research.md`

## `sources/binutils-gdb/libbacktrace/allocfail.sh`
- Shell driver for exhaustive-ish allocation-failure testing. It discovers the number of allocations from `./allocfail`, then reruns the binary with selected failure indices and checks exit status patterns.
- Important logic: exit `99` is treated as hard infrastructure failure; only statuses `0` and `1` are allowed from injected runs. It prints transition points (`Status changed to ... at ...`) rather than every case.
- The adaptive stepping algorithm is the key implementation detail: it starts with step `1`, multiplies the step by `10` after ten consecutive passes, and resets to step `1` on the next failure. This samples long pass regions without making the test too slow.
- Integration role: `Makefile.in` makes `allocfail.sh` part of `TESTS` only for native builds, with `allocfail` generated first. This script is therefore the top-level policy layer for the allocator fault-injection test.
- The comments document expected “success under failure” windows: creation failure, `backtrace_full` switching to `!can_alloc` mode, and a specific ELF build-id debugfile path. Those comments connect directly to runtime fallback behavior in `backtrace.c` and ELF-specific code not shown here.
- Risks/study notes: it assumes stable allocation count and deterministic failure locations. Any allocator-path refactor or backend-specific allocation ordering change can require comment/test expectation updates without changing user-visible API behavior.
