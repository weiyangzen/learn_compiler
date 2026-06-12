# Research: sources/gcc/libgcc/config/nds32/isr-library/restore_partial.inc

## Purpose
Defines the `RESTORE_PARTIAL` macro used by NDS32 interrupt/exception return paths that only need the partial register frame restored. It rebuilds processor state from the stack, restores optional extension state, and finishes by reloading the general registers that the partial-save prologue pushed.

## Important APIs/Data Structures
- `RESTORE_PARTIAL`: top-level macro exported for assembler inclusion.
- `setgie.d` and `dsb`: re-enable global interrupts and serialize state when nested interrupt support is compiled in.
- `lmw.bim`: bulk stack-pop primitive used to recover `IPC`, `IPSW`, and general registers.
- `mtsr`: writes the recovered `IPC` and `IPSW` values back into system registers.
- `RESTORE_FPU_REGS`, `RESTORE_MAC_REGS`, `RESTORE_USR_REGS`: subordinate macros that restore optional extension context before the integer register file is reloaded.

## Control Flow
When `NDS32_NESTED` or `NDS32_NESTED_READY` is defined, the macro first reenables interrupts, executes a barrier, pops the saved `IPC`/`IPSW` pair, and writes those values back into the corresponding system registers. It then invokes the FPU, MAC, and user-register restore helpers in sequence. Finally it reloads the integer register frame in two `lmw.bim` operations, with a reduced-register variant that only restores `r15` in the final step instead of `r15` through `r27`.

## Dependencies
- Compile-time feature flags: `NDS32_NESTED`, `NDS32_NESTED_READY`, `__NDS32_REDUCED_REGS__`, `__NDS32_REDUCE_REGS`.
- Included helper macros: `RESTORE_FPU_REGS`, `RESTORE_MAC_REGS`, `RESTORE_USR_REGS`.
- NDS32 privileged instructions and special registers: `IPC`, `IPSW`, `sp`, `r0`-`r27`.

## Integration Points
This macro is the epilogue counterpart to `SAVE_PARTIAL` and assumes the stack layout produced by the partial-save prologue plus any enabled extension save macros. It is intended to be included into ISR/exception assembly glue rather than linked as a standalone symbol.

## Risks
The macro is tightly coupled to the exact push order used by the save-side code; any mismatch will corrupt the restored context. Nested-interrupt builds rely on the ordering of `setgie.d`, `dsb`, and the `IPC`/`IPSW` reload, so moving those operations can expose race conditions. Reduced-register builds also require the caller to agree on which registers were omitted from the frame.

## Test/Build Signals
There are no runtime self-checks in the file. The main build signal is successful assembly under the expected feature-flag combinations and successful linkage into ISR objects that include the complementary save macros.
