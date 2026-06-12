# Research: sources/cmake/Utilities/cmexpat/lib/xmlrole.h

## Purpose
`xmlrole.h` declares the semantic-role interface for Expat's prolog parser. It maps lexical tokens into higher-level XML roles and exposes the mutable state object needed to walk the prolog and DTD grammar incrementally.

## Important APIs/Data Structures
- The `enum` beginning with `XML_ROLE_ERROR` and `XML_ROLE_NONE` defines the role vocabulary used by the parser. It covers XML declarations, doctype fields, entity and notation declarations, attribute-list details, element-content model operators, processing instructions, comments, and DTD-only cases.
- `PROLOG_STATE` holds:
  - `handler`: current state-machine function.
  - `level`: grouping depth tracker.
  - `role_none`: fallback role for some contexts.
  - `includeLevel`, `documentEntity`, `inEntityValue` when `XML_DTD` is enabled.
- `XmlPrologStateInit(PROLOG_STATE *state)` initializes state for normal document parsing.
- `XmlPrologStateInitExternalEntity(PROLOG_STATE *state)` initializes parsing of an external entity when DTD support is built in.
- `XmlTokenRole(state, tok, ptr, end, enc)` is the public dispatch macro that calls the current handler.

## Control Flow
- Consumers allocate or embed a `PROLOG_STATE`, call one of the init functions, then repeatedly feed tokenizer results through `XmlTokenRole`.
- The header exposes a continuation-style API: callers do not inspect grammar state directly, but advance it by invoking the handler with each token and reading back an `XML_ROLE_*` code.
- Conditional compilation under `XML_DTD` expands both the role set and the state tracked between calls.

## Dependencies
- Includes `xmltok.h` so role consumers share the `ENCODING` type and token definitions with the tokenizer layer.
- Relies on calling-convention macros such as `PTRCALL` inherited through Expat headers included by `xmltok.h`.

## Integration Points
- Used by Expat parser code after lexical tokenization and before declaration-specific parsing logic.
- The role enum is effectively part of the internal contract between `xmlrole.c` and the rest of the parser, so changes to values or ordering would ripple into role-switch logic elsewhere.
- The macro form of `XmlTokenRole` keeps call sites lightweight but also means there is no ABI-stable wrapper function here.

## Risks
- The enum is large and context-sensitive; consumers must not assume roles are globally meaningful without the current parser state.
- `PROLOG_STATE` exposes internal state-machine details in a public struct within the vendored library, so layout changes can break code compiled against the header.
- Macro-dispatched APIs can hide null or uninitialized `handler` problems until runtime.

## Test/Build Signals
- This header gates additional roles and fields behind `XML_DTD`, indicating build-matrix testing matters.
- Its C linkage guards (`extern "C"`) show the interface is intended to be callable from C++ integration code as well as C.
- Because the only callable surface is init plus macro dispatch, test coverage needs to exercise state transitions indirectly through parser flows rather than isolated unit calls alone.
