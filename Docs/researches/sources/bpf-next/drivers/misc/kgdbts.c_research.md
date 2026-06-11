# Research: sources/bpf-next/drivers/misc/kgdbts.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/kgdbts.c`
- Purpose: in-kernel KGDB test suite that acts as a fake KGDB I/O backend and script runner for breakpoint, single-step, bad-memory, NMI, and concurrency tests.
- Important symbols:
  - Transport emulation: `kgdbts_io_ops`, `kgdbts_get_char()`, `kgdbts_put_char()`.
  - Test scripting types: `struct test_struct`, `struct test_state`, arrays like `sw_breakpoint_test`, `sys_open_test`.
  - Packet machinery: `fill_get_buf()`, `validate_simple_test()`, `run_simple_test()`.
  - Core runners: `run_breakpoint_test()`, `run_singlestep_break_test()`, `run_kernel_clone_test()`, `kgdbts_run_tests()`.
  - Boot/runtime configuration: module param `kgdbts`, `__setup("kgdbts="...)`.
- Dependencies/integration:
  - Hooks into KGDB via `kgdb_register_io_module()`.
  - Uses kallsyms lookup to resolve symbol addresses and GDB packet formats to script debugger interactions.
- Risks:
  - Highly stateful global test machinery; not re-entrant and not safe for concurrent invocations.
  - Many tests intentionally crash, hang, or stall CPUs; this is destructive validation code, not ordinary diagnostics.
  - Behavior depends on arch-specific KGDB semantics, breakpoint sizes, and single-step emulation needs.
- Study notes:
  - The file is best read as a tiny state machine interpreter for expected GDB remote protocol exchanges.
  - Optional `F`, `S`, `N`, `I`, `V1`, `V2` config parsing controls which scripted scenarios run.
