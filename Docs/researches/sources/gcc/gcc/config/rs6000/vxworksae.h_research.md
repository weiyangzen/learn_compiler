# Research: sources/gcc/gcc/config/rs6000/vxworksae.h

## Purpose
This header is a tiny VxWorks AE override that adjusts stack-check protection requirements for the PowerPC target.

## Important APIs/Data Structures
- The only exported policy is `STACK_CHECK_PROTECT`, reset to `4096`.

## Control Flow
There is no executable flow. The header simply undefines the inherited `STACK_CHECK_PROTECT` value and replaces it with a fixed 4 KiB reservation, relying on include order to override the base VxWorks configuration.

## Dependencies
- It depends on a broader VxWorks/rs6000 configuration already defining stack-check semantics.
- The meaning of the value is tied to GCC's stack probing logic rather than to code in this file.

## Integration Points
- It integrates with the stack-checking subsystem by reserving enough space for a last-chance handler on this platform variant.
- The header is intended to be layered on top of the canonical VxWorks definitions rather than used independently.

## Risks
- Because the file only changes one macro, it is easy to forget during maintenance, especially if stack-check defaults are adjusted elsewhere.
- A wrong reserve size would likely surface only under stack-exhaustion scenarios, not ordinary builds.

## Test/Build Signals
- Normal compilation should be unaffected.
- The meaningful validation signal is correct stack-probing behavior under near-overflow conditions for the AE runtime.
