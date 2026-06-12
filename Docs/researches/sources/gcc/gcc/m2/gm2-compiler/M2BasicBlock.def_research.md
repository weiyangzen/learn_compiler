# Research: sources/gcc/gcc/m2/gm2-compiler/M2BasicBlock.def

## Purpose
This module exposes the conversion from scope-bounded quadruple sequences into basic blocks suitable for optimization or GCC tree generation.

## Important APIs/Data Structures
`BasicBlock` is an opaque handle and `BasicBlockProc` is the traversal callback type. The API covers construction from a `ScopeBlock` or an explicit quad range (`InitBasicBlocks`, `InitBasicBlocksFromRange`), destruction (`KillBasicBlocks`, `FreeBasicBlocks`), iteration (`ForeachBasicBlockDo`), and metadata access (`GetBasicBlockScope`, `GetBasicBlockStart`, `GetBasicBlockEnd`, `IsBasicBlockFirst`).

## Control Flow
Callers take a scope-oriented quad region, convert it into basic blocks, optionally walk each block through a callback, and then free the resulting structure. The comments state that unreachable quadruples are removed during initialization, so construction is both structural and optimizing.

## Dependencies
The only explicit dependency is `M2Scope.ScopeBlock`, which supplies the quad region to split.

## Integration Points
This module bridges frontend intermediate representation and later optimization/code generation. `M2GCCDeclare` and `M2GenGCC` already reference `BasicBlock`, which makes this interface a shared currency between declaration folding and tree conversion.

## Risks
Because construction removes unreachable quads, behavior can change materially even when callers only expect structural partitioning. Any client that assumes original quad numbering or reachability must respect that rewrite.

## Test/Build Signals
Useful signals are correct block boundaries, correct scope association, and reliable removal of unreachable quads without damaging reachable control flow. Callback signature mismatches would surface immediately at build time.
