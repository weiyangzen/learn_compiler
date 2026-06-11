# Research: sources/bpftrace/src/ast/passes/args_resolver.h

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/args_resolver.h`
- Purpose: declares the args-resolver pass and its custom error type.
- Important symbols/config: `ArgParseError` captures probe name, optional argument name, and detail, then formats a targeted diagnostic in `log()`.
- Dependencies: pass manager and LLVM `ErrorInfo`.
- Integration role: provides structured errors for failures coming from BTF/DWARF/tracepoint argument extraction.
- Risks: error class is narrow and message-only; no extra machine-readable fields beyond the stored strings.
- Study notes: useful mostly as an interface file; actual resolution policy is entirely in the cpp.
