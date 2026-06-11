# Research: sources/elfutils/backends/alpha_retval.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/alpha_retval.c`
Purpose: resolves Alpha function return-value locations based on DWARF type info. Scalars/pointers typically use `$0` or FP regs, while aggregates are returned indirectly via hidden storage pointer in `$0`.

Dependencies: libdw DIE inspection, predefined `Dwarf_Op` sequences, and ABI size/encoding rules. Integration role: ABI-aware return-value reconstruction for debuggers and analyzers.

Risks/study notes: the function treats large or unsupported floating/complex types as aggregates. The fallback `-2` return is a soft “unknown but maybe valid” status rather than a hard parser error.
