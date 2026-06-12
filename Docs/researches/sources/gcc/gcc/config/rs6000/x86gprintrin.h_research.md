# Research: sources/gcc/gcc/config/rs6000/x86gprintrin.h

## Purpose
This header is an aggregate include point for x86 general-purpose-register intrinsic compatibility APIs. In this rs6000 tree it acts as a thin forwarding wrapper rather than implementing operations itself.

## Important APIs/Data Structures
- The file only provides an include guard and includes `<bmiintrin.h>` and `<bmi2intrin.h>`.
- No data structures or inline functions are defined locally.

## Control Flow
The control flow is limited to the include guard. If the header has not been seen before, it pulls in the BMI and BMI2 intrinsic families and stops.

## Dependencies
- Direct dependencies are the `bmiintrin.h` and `bmi2intrin.h` headers named in the file.
- Any actual API surface comes entirely from those included headers, not this wrapper.

## Integration Points
- It provides a stable umbrella header name for code that expects the x86 GPR intrinsic stack to be available through one include.
- In the compatibility tree, it helps preserve x86-oriented include patterns while letting the underlying implementation live elsewhere.

## Risks
- Because it is a wrapper, integration failures will usually be caused by the included headers, but users may still diagnose them at this entry point.
- Changes to include order or feature gating in the included headers can silently alter the visible API surface without any local diff here.

## Test/Build Signals
- The main build signal is whether translation units including this header resolve the BMI/BMI2 intrinsic declarations successfully.
- There are no local runtime semantics to test in this file itself.
