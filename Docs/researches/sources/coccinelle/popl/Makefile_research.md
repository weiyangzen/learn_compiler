# Research: sources/coccinelle/popl/Makefile

## Purpose
Builds the legacy `popl` OCaml library and optional optimized/top-level artifacts. It defines compilation flags, source membership, include paths, and cleanup rules for this subcomponent.

## Important APIs/Data Structures
Key variables are `TARGET`, `SRC`, `SYSLIBS`, `LIBS`, `INCLUDE_PATH`, `OBJS`, and `OPTOBJS`. Main targets are `all`, `all.opt`, `$(TARGET).top`, `$(LIB)`, `$(OPTLIB)`, and multiple `clean::` rules.

## Control Flow
The Makefile conditionally includes configuration, derives object lists from `SRC`, then builds bytecode or native archives from OCaml objects. Pattern rules compile `.ml` and `.mli` files, and cleanup targets remove generated archives, objects, and dependency files.

## Dependencies
Depends on shared make fragments `../Makefile.config`, `../Makefile.local`, and `../Makefile.common`. Build-time library dependencies include `str.cma`, `unix.cma`, `../commons/commons.cma`, and `../globals/globals.cma`.

## Integration Points
This file integrates the POPL translation modules into the larger Coccinelle build. The include path shows direct coupling to `ctl`, `parsing_c`, `parsing_cocci`, and `engine`.

## Risks
The explicit `SRC` list must be updated manually when files are added, and the comment warns about dependency regeneration. Legacy suffix rules and scattered `clean::` stanzas make maintenance straightforward but brittle.

## Test/Build Signals
Successful creation of `popl.cma`, `popl.cmxa`, and `popl.top` is the primary build signal. Failure will usually surface as missing include paths, stale dependencies, or library ordering issues.
