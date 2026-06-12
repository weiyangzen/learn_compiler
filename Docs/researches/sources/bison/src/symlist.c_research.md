# Research: sources/bison/src/symlist.c

Purpose
- Implements the mutable linked-list nodes used while reading grammar declarations and productions, including symbol lists, semantic-type lists, rule metadata storage, and code-property attachment.

Important APIs/Data Structures
- Builds `symbol_list` nodes for either `symbol *` or `semantic_type *` content.
- Exposes constructors, list append/prepend helpers, lookup helpers, length/index accessors, printing, freeing, null-sentinel detection, and `symbol_list_code_props_set`.
- Stores rule-specific metadata such as `rhs_loc`, `ruleprec`, `action_props`, `%empty`, `%dprec`, merger info, and expected conflict counts on LHS nodes.

Control Flow
- `symbol_list_sym_new` initializes a fully populated rule-capable symbol node with default metadata and `code_props_none`.
- `symbol_list_type_new` allocates an inline semantic-type placeholder node used before semantic types are interned into the main tables.
- `symbol_list_type_set` and `symbol_list_code_props_set` walk lists to push type or code metadata into the symbol/semantic-type subsystems.
- `symbol_list_length`, `symbol_list_n_get`, and `symbol_list_null` interpret null-symbol nodes as rule boundary sentinels.

Dependencies
- Includes `system.h` and `symlist.h`, which in turn brings in `scan-code.h`, `symtab.h`, and `named-ref.h`.
- Delegates type and code-property persistence to `symbol_type_set`, `symbol_code_props_set`, and `semantic_type_code_props_set`.

Integration Points
- Acts as the grammar reader's temporary structure for productions, declarations, midrule actions, named references, and symbol/type property lists.
- `action_props.is_value_used` is consumed by action translation and later semantic-value decisions.

Risks
- The same struct serves several roles, so consumers must respect which fields are meaningful for symbols versus semantic-type nodes versus LHS rule anchors.
- Null-symbol sentinel handling is implicit and easy to misuse if callers forget that some lists intentionally terminate before the pointer itself becomes `NULL`.

Test/Build Signals
- Build depends on the symbol and code-property subsystems.
- Useful tests cover midrule metadata preservation, sentinel-aware length/index operations, named-reference cleanup, and correct propagation of `%printer`/`%destructor` data.
