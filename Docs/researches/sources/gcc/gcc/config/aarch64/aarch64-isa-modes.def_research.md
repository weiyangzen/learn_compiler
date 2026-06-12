# Research: sources/gcc/gcc/config/aarch64/aarch64-isa-modes.def

## Purpose
This `.def` file enumerates AArch64 “ISA modes”: pieces of runtime architectural state that change instruction availability or semantics and that the compiler sometimes knows statically. It is a compact declarative source rather than executable code.

## Important APIs/Data Structures
The file expects the includer to define `DEF_AARCH64_ISA_MODE(NAME)`. It then declares three modes: `SM_ON`, `SM_OFF`, and `ZA_ON`. The comments define their semantics: `SM_ON`/`SM_OFF` track known values of `PSTATE.SM`, while `ZA_ON` indicates `PSTATE.ZA` is known enabled.

## Control Flow
There is no runtime control flow in the file itself. Inclusion-time macro expansion lets consumers generate enums, string tables, bit positions, or switch cases from the same canonical list. The final `#undef DEF_AARCH64_ISA_MODE` keeps the include contract local.

## Dependencies
The file depends on consumers honoring the inclusion protocol and interpreting the declared names consistently with SME architectural state. It also assumes the comments’ semantic distinctions remain valid for the surrounding compiler logic.

## Integration Points
Consumers elsewhere in the AArch64 backend can use this file to reason about streaming mode and ZA state in instruction selection, legality checks, or mode-tracking analyses. It is conceptually related to SME-aware code such as the early register allocator’s strided-access handling.

## Risks
The primary risk is drift between this canonical list and the code that interprets it. If new state dimensions are added to SME/SME2 support but not represented here, downstream mode-sensitive logic may stay incomplete while still compiling cleanly.

## Test/Build Signals
Compilation of includers is the structural signal. Functional confidence comes from SME/SME2 code-generation tests that exercise code paths dependent on known `PSTATE.SM` and `PSTATE.ZA` state.
