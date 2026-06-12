# Research: sources/gcc/gcc/m2/pge-boot/Glibm.h

## Purpose
This header defines the gm2 libm wrapper ABI for common transcendental and rounding functions. It aims to keep generated code on a stable math interface rather than binding directly to host libm names.

## Important APIs/Data Structures
The declarations cover sin/cos/tan, sqrt, asin/acos/atan/atan2, exp/log/exp10, pow, floor, and ceil families for multiple floating-point widths. No structs or opaque handles are part of the interface.

## Control Flow
The API is functional and stateless: callers pass numeric values and receive numeric results directly. There is no initialization or configuration surface.

## Dependencies
The header depends only on `stdbool.h` and the common gm2 linkage macros. It hides all direct host math-library dependency details.

## Integration Points
This is the contract implemented partially by `Glibm.cc` and consumed by higher-level numeric utilities such as `StringConvert`. It provides a clean split between gm2 code generation and host math naming.

## Risks
The header declares more wrappers than `Glibm.cc` implements in this subset, so the surface is only partially realized here. That can lead to false confidence during static inspection if one assumes declaration completeness implies implementation completeness.

## Test/Build Signals
Build verification should include symbol coverage for all declared wrappers across the full runtime. Runtime tests can use representative samples from each family to catch calling-convention or linkage errors.
