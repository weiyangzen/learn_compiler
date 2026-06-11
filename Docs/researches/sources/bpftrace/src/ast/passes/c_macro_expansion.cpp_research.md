# Research: sources/bpftrace/src/ast/passes/c_macro_expansion.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/c_macro_expansion.cpp`
- Purpose: expands simple C macros from parsed C definitions into AST expressions.
- Important symbols/config: `CMacroExpander::visit(Expression&)` only handles bare `Identifier` nodes whose names exist in `c_definitions_.macros`; it reparses the macro text as an expression via a fresh `ASTContext`/`Parser`, clones the parsed AST into the main context, and tracks `active_` names to detect recursive expansion.
- Dependencies: `CDefinitions`, AST cloning, parser, visitor, string joining utility.
- Integration role: bridges Clang-collected macro definitions into bpftrace expression AST after C definitions have been parsed.
- Risks: supports only raw identifier macros, not function-like macros; reparsing means malformed macro bodies surface as expansion errors at use sites; recursion detection is name-stack based.
- Study notes: this is deliberately narrow. It is best read as “macro constant expansion” rather than full C preprocessor emulation.
