# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/funcrelocbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/funcrelocbug.s`
- Purpose: Complex functional relocation regression involving procedure labels, dynamic calls, runtime trampolines, and cache synchronization.
- Important symbols/configuration: Functions `g`, `f2___4`, `f`, `main`; literal trampoline `L$TRAMP0000`; uses `$$dyncall`, copies trampoline words into stack memory, flushes/invalidates caches with `fdc/fic/sync`, and calls through generated code.
- Dependencies/integration: Imports `abort`, `exit`, `__main`; depends on correct code/data relocation, function-label handling, stack-frame metadata, and executable trampoline generation.
- Risks/study notes: High-value study file for HPPA function descriptors, trampolines, and relocations that must survive self-modifying code setup.
