# Research: sources/gcc/gcc/reg-notes.def

## Purpose
`reg-notes.def` is the master declarative list of RTL register-note kinds. GCC source files include it with different `DEF_REG_NOTE` macro definitions to generate enums, tables, or other metadata for the `REG_NOTES` chains attached to RTL instructions.

## Important APIs/Data Structures
- Macro protocol:
  - `DEF_REG_NOTE(...)` must be defined by the includer.
  - `REG_NOTE(NAME)` expands shorthand note names to `REG_<NAME>`.
  - `REG_CFA_NOTE(NAME)` defaults to `REG_NOTE(NAME)` but can be overridden to distinguish CFA/frame notes.
- The file defines note families for:
  - liveness and scheduling (`REG_DEAD`, `REG_UNUSED`, `REG_DEP_*`)
  - equivalence and value tracking (`REG_EQUIV`, `REG_EQUAL`)
  - branch profiling/prediction (`REG_BR_PROB`, `REG_BR_PRED`)
  - CFA/DWARF frame annotations (`REG_CFA_*`)
  - exception/control-flow metadata (`REG_EH_REGION`, `REG_NORETURN`, `REG_NON_LOCAL_GOTO`)
  - call-specific metadata (`REG_CALL_DECL`, `REG_UNTYPED_CALL`, `REG_CALL_NOCF_CHECK`, `REG_CALL_ARG_LOCATION`)
  - assorted pass communication notes like `REG_RETURNED`, `REG_STACK_CHECK`, and `REG_SAVE_NOTE`.

## Control Flow
There is no runtime algorithm here; control flow is compile-time and macro-driven. A consumer defines `DEF_REG_NOTE`, includes this file, and receives one expansion per declared note in a canonical order. The comments document the expected payload shape and semantics of each note kind so producers and consumers of RTL notes agree on how to interpret the attached `rtx`.

## Dependencies
- Inclusion context must provide `DEF_REG_NOTE`.
- The surrounding RTL infrastructure must define `REG_NOTES` chains and the note payload conventions (`EXPR_LIST`, `INSN_LIST`, `INT_LIST`, `SYMBOL_REF`, etc.).
- DWARF frame generation and scheduler code depend on the CFA and dependency note subsets described here.

## Integration Points
- Acts as a shared contract across many backend and optimization passes.
- Scheduler code uses the dependency notes.
- Frame/unwind generation uses the `REG_CFA_*` notes attached to `RTX_FRAME_RELATED_P` insns.
- Profiling, exception handling, IRA/caller-save coordination, stack checking, and control-flow hardening all exchange metadata through note kinds defined here.

## Risks
- Because this is the canonical registry, semantic drift between comments, producers, and consumers can create subtle compiler bugs.
- The note payload type is not enforced by the file itself; misuse is possible if a pass attaches the wrong `rtx` shape for a given note kind.
- Ordering and naming stability matter for generated enums and any code that serializes or switches on note identifiers.

## Test/Build Signals
- The file is purely declarative; build success depends on every includer defining `DEF_REG_NOTE` consistently.
- Comments are effectively part of the contract because they explain payload shape and intended consumers.
- No tests are embedded here; validation happens indirectly when RTL passes, debug/unwind generation, scheduling, and call handling use the generated note definitions.
