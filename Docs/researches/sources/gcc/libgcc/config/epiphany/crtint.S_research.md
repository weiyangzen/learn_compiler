# Research: sources/gcc/libgcc/config/epiphany/crtint.S

## Purpose
This assembly source in `sources/gcc/libgcc/config/epiphany/crtint.S` provides target-specific runtime glue that libgcc cannot express efficiently in portable C. It exports ABI-visible entry points and/or section fragments that are selected by the libgcc build for the target.

## Important APIs/Data Structures
The file is intentionally small; its main surface area is the single exported symbol or section fragment defined in the body.

## Control Flow
Control flow is minimal and linear: these fragments either emit a prologue/epilogue around `.init`/`.fini` or write one or two target configuration registers during startup. Their effect is mostly positional in the final link rather than algorithmic.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
Startup/shutdown integration happens through section ordering: the linker places this fragment next to other crt pieces so constructors, destructors, or configuration writes run automatically.

## Risks
Handwritten assembly is tightly coupled to calling convention, register allocation rules, and instruction semantics; silent ABI drift would break it badly. CRT fragments are position-sensitive. Small prologue/epilogue mismatches or section-ordering changes can break process startup, constructor order, or interrupt/exit behavior.

## Test/Build Signals
Build/run signal: correct linking places the emitted code in `.init`/`.fini`; runtime validation is successful constructor/destructor execution or, for hardware CRTs, clean startup/exit behavior. Startup objects are usually validated indirectly: the target must link, enter user code, run constructors/destructors, and return/exit without corrupting the stack or control flow.
