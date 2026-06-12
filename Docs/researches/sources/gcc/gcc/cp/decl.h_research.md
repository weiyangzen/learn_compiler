# Research: sources/gcc/gcc/cp/decl.h

## Purpose

`decl.h` is a narrow C++ frontend interface header for declaration processing. It exposes the declarator-context enum used to interpret parsed declarators, publishes the main `grokdeclarator` entry point, and defines the global deprecation-state controls that suppress or permit diagnostics while declarations are being analyzed.

## Important APIs/Data Structures

`enum decl_context` is the central data structure in this header. It distinguishes the syntactic and semantic role of a declarator, including ordinary declarations (`NORMAL`), function definitions (`FUNCDEF` and `MEMFUNCDEF`), parameters (`PARM`, `TPARM`, `CATCHPARM`), class members (`FIELD`, `BITFIELD`), and type-only contexts (`TYPENAME`, `TEMPLATE_TYPE_ARG`).

`grokdeclarator(const cp_declarator *, cp_decl_specifier_seq *, enum decl_context, int, tree *)` is the main exported semantic-construction API. The signature shows that declarator processing combines parsed declarator structure, a declaration-specifier sequence, a context discriminator, mode flags, and an out-parameter tree hook.

`name_unnamed_type(tree, tree)` is the other exported helper. Its presence here indicates that declarator processing may need to retroactively assign linkage-facing names to otherwise unnamed types.

`enum deprecated_states` and the global `deprecated_state` encode diagnostic policy. The three states distinguish normal behavior from suppression for deprecated items and the stronger suppression mode used while handling unavailable/deprecated declarations.

## Control Flow

This header does not implement behavior, but it defines the control inputs for declaration processing elsewhere in the frontend. Parser and semantic code call `grokdeclarator`, pass one `decl_context` value, and thereby select the semantic path that downstream implementation should take for the same syntactic declarator form.

The deprecation state is also part of control flow, but as ambient global state rather than an explicit function parameter. Code entering declaration processing can switch `deprecated_state` so that uses of deprecated names inside a deprecated declaration do not recursively trigger noise. That makes the diagnostic path stateful across nested declaration work.

## Dependencies

`decl.h` depends on GCC C++ frontend tree and parser types without including them itself. The declarations require `tree`, `cp_declarator`, and `cp_decl_specifier_seq` to be visible first, so this header is intentionally lightweight and meant to be included from already-initialized frontend translation units.

Because it exports only enums, extern declarations, and one global variable, the header avoids backend or middle-end dependencies directly. Its real dependency surface is the broader C++ frontend type system defined in neighboring headers such as `cp-tree.h`.

## Integration Points

This header is an interface seam between parser-produced declarator structures and semantic declaration building. Any frontend code that needs to convert parsed declarators into `tree` declarations must agree on the `decl_context` values declared here.

Within the listed sources, `decl2.cc` includes `decl.h`, which shows the header participates in the same declaration-processing subsystem as end-of-TU cleanup, type construction helpers, and linkage bookkeeping.

The exported `deprecated_state` also integrates with declaration diagnostics outside this header. Code that warns about unavailable or deprecated uses must honor this shared state to avoid duplicate or contextually wrong diagnostics.

## Risks

The header is small but high leverage. If a caller passes the wrong `decl_context`, `grokdeclarator` can interpret the same parsed form under the wrong semantic rules, which is the kind of bug that tends to surface far away as malformed declarations or incorrect diagnostics.

The global `deprecated_state` is another risk surface. Because it is ambient mutable state rather than a scoped object in this header, mismatched save/restore behavior elsewhere could suppress warnings too broadly or emit warnings that should have been intentionally silenced.

## Test/Build Signals

The file’s build signal is primarily ABI-like stability within the frontend: many C++ parser and semantic units must compile against the same enum values and function signatures.

The explicit comment on `deprecated_states` documents a concrete diagnostic policy, so warning-behavior regression tests around deprecated declarations are the natural signal that this interface is still being honored.

Because this is only a header, there are no local asserts or runtime checks here; its correctness is validated indirectly by successful compilation of dependent frontend units and by behavioral tests of declaration parsing and warning emission.
