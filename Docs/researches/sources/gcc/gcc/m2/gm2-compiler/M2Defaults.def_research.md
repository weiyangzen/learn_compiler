# Research: sources/gcc/gcc/m2/gm2-compiler/M2Defaults.def

## Purpose
This module exposes default search-path and option strings derived from the environment for gm2 startup behavior.

## Important APIs/Data Structures
The interface exports two procedures, `GetSearchPath()` and `GetOptions()`, both returning `DynamicStrings.String`. The comments tie them directly to the `M2PATH` and `M2OPTIONS` environment variables.

## Control Flow
Callers query these procedures when they need default path or option text before or while processing explicit command-line settings. The wording "returns a copy" implies the caller receives an owned string rather than a borrowed pointer into process environment storage.

## Dependencies
It depends only on `DynamicStrings.String`.

## Integration Points
This module connects process environment defaults to module search logic and driver option setup. It is likely consulted early in driver initialization.

## Risks
Environment-derived defaults are inherently global and ambient, so reproducibility depends on the external shell environment. Ordering with explicit command-line overrides also matters even though it is not expressed in this interface.

## Test/Build Signals
Useful signals are correct capture of unset versus set environment variables and correct string copying semantics. Build breakage is unlikely because the surface is minimal.
