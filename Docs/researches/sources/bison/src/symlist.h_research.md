# Research: sources/bison/src/symlist.h

Purpose
- Defines the linked-list structure used during grammar parsing to represent symbols, semantic types, rules, and rule-attached metadata before the grammar is packed into final tables.

Important APIs/Data Structures
- Defines `struct symbol_list` with content discriminators, named references, symbol locations, midrule links, rule-level metadata, action properties, and the next pointer.
- Declares constructors, list manipulation helpers, lookup/index helpers, `symbol_list_null`, and `symbol_list_code_props_set`.

Control Flow
- The header reflects the parser-reader workflow: build lists incrementally, attach rule metadata on LHS nodes, resolve types and code properties, then eventually free the temporary list structure.

Dependencies
- Depends on `location.h`, `scan-code.h`, `symtab.h`, and `named-ref.h`.
- The struct directly embeds `code_props`, so it is tightly coupled to action-scanner semantics.

Integration Points
- Shared by grammar scanning/reading, semantic-action translation, named-reference handling, and symbol/type declaration processing.
- Midrule-specific fields connect list nodes back into the eventual LR and semantic analysis pipeline.

Risks
- The polymorphic struct packs many responsibilities into one layout, which increases the chance of field misuse.
- Callers must understand that some rule metadata belongs only on the synthetic LHS node of a rule.

Test/Build Signals
- Build changes here would ripple into the grammar reader and action scanner immediately.
- Structural tests should verify node initialization defaults, sentinel conventions, and correct distinction between symbol and semantic-type nodes.
