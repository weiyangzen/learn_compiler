# Research: sources/bpftrace/src/ast/passes/printer.h

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/printer.h`
- Purpose: declares the printer subsystem.
- Important symbols: `Buffer`, `FormatMode`, `Formatter`, `Printer`, default width `90`.
- Integration role: public interface for AST serialization/debug dumping.
- Study note: `Printer` reconstructs metadata from `ASTContext` per visit, while `Formatter` is the real recursive engine.
