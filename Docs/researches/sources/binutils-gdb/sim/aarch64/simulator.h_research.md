# Research: sources/binutils-gdb/sim/aarch64/simulator.h

Source group: `group-000594-e73382b89608`
Grouped report: `Docs/researches/groups/group-000594-e73382b89608_research.md`

## `sources/binutils-gdb/sim/aarch64/simulator.h`
Purpose: public AArch64 simulator interface for setup and execution entrypoints.

Important symbols/configuration:
- `TOP_LEVEL_RETURN_PC` is a sentinel return address (`0xffffffffffffffecULL`) used to detect unwinding out of the top frame.
- `aarch64_init(sim_cpu *, uint64_t)` initializes architectural state before execution; the comment says it seeds SP/FP/PC and sets LR to the sentinel.
- `aarch64_run(SIM_DESC)` runs until top-level return, halt/break, or error.
- `aarch64_get_func(SIM_DESC, uint64_t)` and `aarch64_init_LIT_table(void)` suggest symbol/function lookup and literal-table setup support.

Dependencies:
- System headers: `<sys/types.h>`, `<setjmp.h>`.
- Simulator-local headers: `"sim-main.h"` and `"decode.h"`.

Integration role:
- This header is the narrow contract between generic simulator infrastructure and the AArch64 execution engine/decoder.

Risks:
- Core initialization semantics are comment-driven here; callers must respect the “call from alt stack with current C stack top” requirement.
- The sentinel-PC mechanism is ABI-sensitive: any code that can legitimately branch/return to that value would confuse termination logic.

Study notes:
- Read this as an API/contract file; actual register layout and decode/execution behavior are elsewhere.
- The comments are important because the function signatures alone do not expose stack/FP/LR conventions.
