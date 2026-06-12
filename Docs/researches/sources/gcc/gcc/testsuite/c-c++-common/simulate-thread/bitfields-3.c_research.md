# Research: sources/gcc/gcc/testsuite/c-c++-common/simulate-thread/bitfields-3.c

## Purpose
- Exercises link-time behavior rather than only front-end compilation.
- The file models data-race-sensitive updates under the simulate-thread harness to catch torn or over-wide stores.

## Important APIs/Data Structures
- Locally defined functions: `simulate_thread_other_threads`, `simulate_thread_step_verify`, `simulate_thread_final_verify`, `__attribute__`, `main`.
- Named data structures in local text: structs `bits`.
- Attributes appear in the source, including `noinline`.

## Control Flow
- Local function flow summary: `simulate_thread_other_threads`: mostly straight-line expressions/returns. `simulate_thread_step_verify`: if x1; calls `printf`. `simulate_thread_final_verify`: if x1; calls `printf`. `__attribute__`: calls `update_c`. `__attribute__`: calls `simulate_thread_main`, `update_c`. `main`: calls `simulate_thread_main`, `simulate_thread_done`.

## Dependencies
- Local includes: `../../gcc.dg/simulate-thread/simulate-thread.h`.
- System headers referenced: `<stdio.h>`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do link`; `dg-options "-fno-allow-store-data-races"`; `dg-final { simulate-thread`.
- The simulate-thread harness hooks are implemented locally through `simulate_thread_other_threads`, `simulate_thread_step_verify`, `simulate_thread_final_verify`.

## Risks
- Primary risk is semantic drift between the narrow test pattern here and future compiler canonicalization or feature evolution.

## Test/Build Signals
- Declared test action: `link`.
- Option signals: `dg-options "-fno-allow-store-data-races"`.
- Post-build checks: `dg-final { simulate-thread`.
