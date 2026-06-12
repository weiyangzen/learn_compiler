# Research: sources/gcc/libgcc/config/moxie/crtn.S

## Purpose
This file terminates the Moxie `.init` and `.fini` sections with explicit returns. It is the closing crt fragment that guarantees control can leave those sections cleanly.

## Important APIs/Data Structures
It contributes only to sections ".init", ".fini" and emits plain `ret` instructions rather than new callable APIs.

## Control Flow
Control flow is as small as possible: the `.init` and `.fini` tails each just return.

## Dependencies
It depends on `crti.S` or other prior fragments having established the section entry points.

## Integration Points
This object should be the last thing linked among the crt fragments so any additional `.init` or `.fini` code executes before the terminal `ret`.

## Risks
If later objects append more code after these returns, that code becomes dead. That makes link ordering the critical integration concern.

## Test/Build Signals
The main build signal is successful integration into the Moxie runtime startup objects. Runtime checks are lightweight: startup must enter and leave `.init` and `.fini` correctly, and soft-float code must match the compiler ABI.
