# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/torture/switch-enum-pr105273-doom-p_floor.c

## Purpose
Reduced from linuxdoom-1.10's p_floor.c (GPLv2). It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is driven mainly through `EV_BuildStairs`.

## Important APIs/Data Structures
Functions under test: int EV_BuildStairs( line_t* line, stair_e type ). Type aliases: typedef struct line_s line_t; typedef struct { fixed_t floorheight; } sector_t; typedef enum { build8, turbo16 } stair_e; typedef struct { fixed_t floordestheight; fixed_t speed; } floormove_t. Named structs/unions/enums referenced: struct line_s. External interfaces referenced: extern sector_t* sectors.

## Control Flow
Defines 1 function(s): EV_BuildStairs. Observable branching/iteration constructs: switch x1, while x1, return x1.

## Dependencies
Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-bogus. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
Control-flow reshaping around `switch` statements can alter scope/lifetime semantics and invalidate the intended coverage. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Signal summary: warnings=0, errors=0, bogus-checks=2, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
