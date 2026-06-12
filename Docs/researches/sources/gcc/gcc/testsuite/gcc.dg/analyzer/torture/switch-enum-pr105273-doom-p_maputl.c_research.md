# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/torture/switch-enum-pr105273-doom-p_maputl.c

## Purpose
Reduced from linuxdoom-1.10's p_maputl.c (GPLv2). It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is driven mainly through `P_BoxOnLineSide`.

## Important APIs/Data Structures
Functions under test: int P_BoxOnLineSide( fixed_t* tmbox, line_t* ld ). Type aliases: typedef int fixed_t; typedef struct { fixed_t x; fixed_t y; } vertex_t; typedef enum { ST_HORIZONTAL, ST_VERTICAL, ST_POSITIVE, ST_NEGATIVE } slopetype_t; typedef struct line_s { vertex_t* v1; fixed_t dx; fixed_t dy; slopetype_t slopetype; } line_t. Named structs/unions/enums referenced: struct line_s.

## Control Flow
Defines 1 function(s): P_BoxOnLineSide. Observable branching/iteration constructs: if x3, switch x1, return x2.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-bogus. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
Control-flow reshaping around `switch` statements can alter scope/lifetime semantics and invalidate the intended coverage. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Signal summary: warnings=0, errors=0, bogus-checks=2, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
