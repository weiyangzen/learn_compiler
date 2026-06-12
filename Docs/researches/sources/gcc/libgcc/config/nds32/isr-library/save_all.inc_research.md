# Research: sources/gcc/libgcc/config/nds32/isr-library/save_all.inc

## Purpose
Defines `SAVE_ALL`, the full interrupt-context save macro for the NDS32 ISR library. It captures the general register file, optional extension state, and interrupt return state so common ISR bodies can run against a complete `NDS32_CONTEXT` frame.

## Important APIs/Data Structures
- `SAVE_ALL`: exported macro.
- `smw.adm`: bulk stack-push instruction used for general registers and saved status words.
- `SAVE_USR_REGS`, `SAVE_MAC_REGS`, `SAVE_FPU_REGS`: helper macros for extension-specific context.
- `mfsr`: reads `IPC`, `IPSW`, and optionally `ITYPE`.
- `NDS32_CONTEXT`: not declared here, but the comment explicitly identifies `$r1` after saving as a pointer to that stacked context image.

## Control Flow
The file has two compile-time implementations. In 4-byte vector builds it saves general registers directly in the macro, using a reduced-register variant when requested, then saves user/MAC/FPU state, pushes `IPC` and `IPSW`, points `r1` at the stacked context, and derives the vector ID in `r0` from `ITYPE`. In non-4-byte builds the vector stub is expected to have done more of the prologue already, so `SAVE_ALL` only saves the extension state, pushes `IPC`/`IPSW`, and sets `r1` to the context pointer.

## Dependencies
- Feature flags: `__NDS32_ISR_VECTOR_SIZE_4__`, `__NDS32_REDUCED_REGS__`, `__NDS32_REDUCE_REGS`.
- Helper macros for user, MAC, and FPU state saving.
- NDS32 special registers: `IPC`, `IPSW`, `ITYPE`.
- Calling convention agreement that `r0` carries the vector ID and `r1` carries the context pointer after expansion.

## Integration Points
This is a core prologue building block for common ISR entry code. It pairs with the library’s restore-side macros and with vector stubs whose size determines whether register pushing happens here or partly in the vector section.

## Risks
The two compile-time paths encode different assumptions about prior vector-stub work. If the vector-size configuration and the actual stub implementation diverge, the stacked frame will be malformed. The derived vector ID logic also assumes the `ITYPE` encoding keeps the VID in bits 11:5, so architectural changes there would silently misroute handlers.

## Test/Build Signals
Successful assembly across 4-byte and non-4-byte vector configurations is the basic build signal. Integration tests should confirm that ISR code receives a valid vector ID in `r0`, a valid context pointer in `r1`, and that full context restore returns to the interrupted state cleanly.
