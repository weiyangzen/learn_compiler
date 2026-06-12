# Research: sources/cmake/Utilities/cmexpat/lib/xmlrole.c

## Purpose
`xmlrole.c` implements Expat's prolog-role state machine. It takes tokenizer outputs from `xmltok` and assigns semantic roles for XML prolog, DTD, entity, notation, attribute-list, and element-declaration constructs so the higher-level parser can interpret tokens in context rather than as raw lexical classes.

## Important APIs/Data Structures
- `PROLOG_STATE` from `xmlrole.h` carries the active handler, nesting level, default role, and DTD-related flags such as `includeLevel`, `documentEntity`, and `inEntityValue`.
- `PROLOG_HANDLER` is the internal function signature used for all role-state handlers.
- `XmlPrologStateInit()` initializes a fresh document prolog state by setting `handler = prolog0` and resetting DTD flags.
- `XmlPrologStateInitExternalEntity()` initializes the external-entity entry path under `XML_DTD`.
- Internal handlers such as `prolog0`, `doctype*`, `entity*`, `notation*`, `attlist*`, `element*`, `externalSubset*`, and `condSect*` encode the grammar as explicit state transitions.
- Keyword tables like `KW_DOCTYPE`, `KW_ATTLIST`, `KW_ELEMENT`, `KW_ENTITY`, `KW_PUBLIC`, and `KW_SYSTEM` drive ASCII keyword matching via `XmlNameMatchesAscii`.

## Control Flow
- The file is organized as a hand-written state machine: each handler inspects the current token and either returns an `XML_ROLE_*` value or switches `state->handler` to a new function for the next token.
- Entry starts in `prolog0`, which accepts whitespace, XML declaration, PI, comments, BOM, `<!DOCTYPE ...>`, or the transition to instance content.
- `common()` is the failure path. It emits `XML_ROLE_INNER_PARAM_ENTITY_REF` for the narrow DTD case of inner parameter entity references; otherwise it switches the state to `error` and returns `XML_ROLE_ERROR`.
- Once `error` is entered, later role lookups return `XML_ROLE_NONE`, making the caller treat the stream as no longer recoverable at the role layer.
- DTD-specific builds add external subset and conditional section handlers, including include/ignore nesting tracking through `includeLevel`.

## Dependencies
- Includes `xmlrole.h` for public role/state declarations.
- Depends on `xmltok.h` token and encoding APIs, especially `XmlNameMatchesAscii` and token constants like `XML_TOK_DECL_OPEN` and `XML_TOK_INSTANCE_START`.
- Uses Expat internal headers `internal.h`, `expat_external.h`, `expat_config.h`, and character constants from `ascii.h`.

## Integration Points
- The parser drives this file through the `XmlTokenRole(state, tok, ptr, end, enc)` macro from `xmlrole.h`.
- Correct behavior assumes the tokenizer has already validated the lexical token boundaries; role handlers mostly focus on grammar and keyword sequencing.
- DTD-enabled parser code depends on the returned `XML_ROLE_*` values to distinguish declarations, entity definitions, attribute defaults, content models, and conditional sections.

## Risks
- The grammar is encoded as many small state handlers with implicit transition coupling; changes are easy to regress if one handler fails to update `state->handler` consistently.
- Build-time feature flags materially change behavior. `XML_DTD` adds roles, state fields, and alternate entry points, so documentation or tests that ignore the macro split can miss active code paths.
- Keyword recognition is ASCII-name based, so any change in tokenizer name semantics or min-bytes-per-char assumptions can break role assignment indirectly.

## Test/Build Signals
- The file contains explicit LCOV exclusion markers around paths considered unreachable, which signals coverage-driven maintenance.
- It is C code in the vendored `cmexpat` library and is compiled as part of Expat integration rather than a standalone target in the listed files.
- The clean separation between tokenization (`xmltok`) and role assignment (`xmlrole`) suggests parser tests need both lexical and grammar-level coverage, especially around DTD and external-entity modes.
