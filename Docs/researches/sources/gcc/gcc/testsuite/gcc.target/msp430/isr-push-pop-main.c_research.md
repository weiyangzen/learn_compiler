# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/isr-push-pop-main.c

## Purpose
This MSP430 testsuite file targets interrupt attribute handling and ISR code generation. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Macros/constants steering the scenario include `SETUP_REGS`, `TRASH_REGS`, `CHECK_REGS`. Attributes explicitly exercised include `noinline`, `lower`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Local includes: `isr-push-pop-isr-430x.c` (also part of this assigned subset), `isr-push-pop-leaf-isr-430x.c` (also part of this assigned subset), `isr-push-pop-isr-430.c` (also part of this assigned subset), `isr-push-pop-leaf-isr-430.c` (also part of this assigned subset).

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. It also follows the testsuite pattern of reusing helper translation units by textual inclusion while changing only local options or expected outputs.

## Risks
The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do run }.
