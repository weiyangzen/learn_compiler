# Research: sources/gcc/gcc/config/rs6000/biarch64.h

## Purpose
This header is a minimal feature switch that enables bi-architecture support for RS/6000 targets that can build both 32-bit and 64-bit variants.

## Important APIs/Data Structures
- `RS6000_BI_ARCH` is set to `1`, which downstream configuration headers test when selecting default masks, multilib behavior, and spec expansions.

## Control Flow
There is no local control flow. The effect is entirely indirect: other headers branch on `#ifdef RS6000_BI_ARCH` to alter default target masks and tool specs.

## Dependencies
- The surrounding RS/6000 target configuration stack, especially versioned AIX and Darwin headers that consult `RS6000_BI_ARCH`.

## Integration Points
This file is used as a cover fragment to enable 32/64-bit multilib-aware configurations without duplicating logic in each versioned header.

## Risks
- Because the file is so small, its meaning depends completely on consistent use by other headers. If one layer forgets to check `RS6000_BI_ARCH`, defaults can silently diverge between targets.

## Test/Build Signals
The relevant signal is whether multilib-aware targets pick the intended 64-bit defaults and still honor explicit 32-bit mode selections during compile and link steps.
