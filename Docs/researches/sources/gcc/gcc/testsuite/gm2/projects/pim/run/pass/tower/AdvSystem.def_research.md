# Research: sources/gcc/gcc/testsuite/gm2/projects/pim/run/pass/tower/AdvSystem.def

## Purpose
Defines the Modula-2 interface `AdvSystem` for its testsuite scenario. The file fixes the exported contract that companion modules, C stubs, or C++ harnesses compile against.

## Important APIs/Data Structures
Primary module: `AdvSystem`. Qualified exports: ManWeight, MaxNoOfPlayers, Man, TypeOfDeath, Player, PlayerSet, PlayerNo, ArrowArgs, and 26 more. Procedure declarations: ClientRead, DefaultWrite, ReadString, AssignOutputTo, UnAssign, IsPlayerActive, PlayerNo, StartPlayer, and 18 more. Declared types/data shapes: TypeOfDeath, PlayerSet, Man.

## Control Flow
As a definition module, runtime flow is indirect: importing code calls procedures such as ClientRead, DefaultWrite, ReadString, AssignOutputTo, UnAssign, IsPlayerActive, PlayerNo, StartPlayer, and 18 more, while this file only freezes signatures, exported names, and data layout expectations.

## Dependencies
Imported modules or source references: SEMAPHORE, ProcessArgs, Executive, ProcArgs. Testsuite mode inferred from path: `run`. The module also depends on a matching implementation, client, or foreign stub elsewhere in the same testcase family.

## Integration Points
The definition module is the main integration seam for GM2 tests: importer modules, generated code, and optional C/C++ stubs must agree with its exported names and data shapes.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior. Opaque or small interface modules can miss mismatches that only appear in richer implementation modules.

## Test/Build Signals
Testsuite mode inferred from path: `run`. Compile, link, or runtime acceptance is driven by whichever GM2 harness imports this definition module.
