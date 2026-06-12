# Research: sources/gcc/gcc/config/msp430/README.txt

## Purpose
Captures one target-specific usage warning for MSP430 users: the port does not prefix symbols with underscores, so C identifiers that look like register names can collide with assembler register syntax.

## Important APIs/data structures
- No code-level APIs or data structures are defined.
- The substantive interface contract is the naming rule: symbols like `R12`/`r12` are unsafe in user code.

## Control flow
- There is no executable control flow. The file is documentation consumed by humans.
- The implied build flow is assembler parsing: if a C symbol matches a register token, assembly may fail or execute incorrectly.

## Dependencies
- Depends on MSP430 assembler behavior that cannot distinguish symbol names from register names in this namespace.
- Relates indirectly to the register names declared in `msp430.h`.

## Integration points
- User documentation for the MSP430 GCC port.
- Helps explain seemingly unrelated assembler or runtime failures caused by symbol naming.

## Risks
- The warning is easy to overlook because it is not enforced by the compiler.
- The documented examples mention lowercase `r12`, but the backend also accepts lowercase register aliases, so the collision surface is broad.

## Test/build signals
- A negative test would declare a symbol such as `int r12;` and confirm assembly diagnostics or misbehavior.
- A documentation-quality signal is whether user-facing manuals or release notes preserve this warning.
