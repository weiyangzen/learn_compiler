# Research: sources/gcc/gcc/testsuite/c-c++-common/simulate-thread/bitfields-4.c

## Purpose
- Exercises link-time behavior rather than only front-end compilation.
- The file models data-race-sensitive updates under the simulate-thread harness to catch torn or over-wide stores.

## Important APIs/Data Structures
- Locally defined functions: `simulate_thread_other_threads`, `simulate_thread_step_verify`, `simulate_thread_final_verify`, `__attribute__`, `main`.
- Named data structures in local text: structs `bits`.
- Attributes appear in the source, including `noinline`.

## Control Flow
- Local function flow summary: `simulate_thread_other_threads`: mostly straight-line expressions/returns. `simulate_thread_step_verify`: if x1; calls `printf`. `simulate_thread_final_verify`: if x1; calls `printf`. `__attribute__`: calls `simulate_thread_main`. `main`: calls `calloc`, `simulate_thread_main`, `simulate_thread_done`.

## Dependencies
- Local includes: `../../gcc.dg/simulate-thread/simulate-thread.h`.
- System headers referenced: `<stdio.h>`, `<stdlib.h>`.
- Target/harness gating appears via directives such as `dg-skip-if "requires hosted libstdc++ for stdlib calloc" { ! hostedlib`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do link`; `dg-options "-fno-allow-store-data-races"`; `dg-final { simulate-thread`; `dg-skip-if "requires hosted libstdc++ for stdlib calloc" { ! hostedlib`.
- The simulate-thread harness hooks are implemented locally through `simulate_thread_other_threads`, `simulate_thread_step_verify`, `simulate_thread_final_verify`.

## Risks
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `link`.
- Option signals: `dg-options "-fno-allow-store-data-races"`.
- Post-build checks: `dg-final { simulate-thread`.
- Environment gating: `dg-skip-if "requires hosted libstdc++ for stdlib calloc" { ! hostedlib`.
