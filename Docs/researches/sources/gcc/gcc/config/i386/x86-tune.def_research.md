# Research: sources/gcc/gcc/config/i386/x86-tune.def

## Purpose
This file is the declarative catalog of x86 tuning knobs. Each `DEF_TUNE` entry names one behavioral feature and binds it to the set of CPU masks that enable it.

## Important APIs/Data Structures
- `DEF_TUNE(name, string_name, cpu_mask)` is the core macro contract.
- The file is organized into major categories: scheduling, calling-sequence shaping, branch/front-end tuning, integer selection, x87 tuning, SSE tuning, AVX tuning, and historical compatibility knobs.
- CPU mask expressions such as `m_CORE_ALL`, `m_ZNVER`, `m_GENERIC`, and `~m_386` are the central data representation.

## Control Flow
There is no runtime control flow here. The file is consumed by macro re-inclusion elsewhere to generate enums, tables, option parsing support, or target feature bitsets. The meaningful structure is its ordered sequence of `DEF_TUNE` definitions and the surrounding comments that document intended semantics.

## Dependencies
The file depends on the consumer defining `DEF_TUNE` and on a shared vocabulary of CPU-mask constants and processor naming conventions. Its header comment also documents upstream dependencies: adding a CPU requires coordinated updates in `i386.h`, `i386.cc`, machine descriptions, and scheduler hooks.

## Integration Points
This is a central configuration source for x86 backend heuristics. `x86-tune-sched.cc`, machine descriptions, cost tables, and option handling all indirectly depend on these flags remaining consistent with real processor capabilities.

## Risks
The main risk is drift between declarative masks and actual backend behavior. A new CPU can be added with incomplete flag coverage, old comments can become false as hardware evolves, and some entries already call out known approximation issues such as partial fusion support and historically weak branch-hint behavior.

## Test/Build Signals
The file has no executable code. Build-time signals come from macro consumers: syntax errors break table generation, while semantic mistakes show up as target-specific codegen regressions, scheduler mismatches, or changed optimization defaults under `-mtune=` selections.
