# Research: sources/gcc/gcc/rust/ast/rust-ast-fragment.h

## Purpose
`rust-ast-fragment.h` declares the AST fragment abstraction used as the output type for Rust macro expansion and transcription. Its job is to represent either a complete expansion result or an error, while preserving both AST nodes and their backing tokens.

## Important APIs/data structures
The main enum is `FragmentKind` with `Complete` and `Error`. `class Fragment` stores a `FragmentKind`, `std::vector<SingleASTNode> nodes`, and `std::vector<std::unique_ptr<AST::Token>> tokens`. Public API includes copy construction/assignment, factories `create_error` and `create_empty`, constructors for complete fragments, accessors, predicates about error and fragment kind, typed extractors for expression/type/pattern fragments, and `accept_vis(ASTVisitor&)`. The header also defines `InvocKind` (`Expr`, `Semicoloned`), `AsmKind` (`Global`, `Inline`), and `MacroTranscriberFunc`, a function type returning `tl::optional<Fragment>`.

## Control flow
The header describes a two-level workflow. Macro code constructs fragments, possibly with multiple `SingleASTNode`s to represent syntax that expands into several AST nodes, and later consumers either visit the contained nodes or extract a single typed node when the fragment shape allows it. Private helpers `is_single_fragment`, `is_single_fragment_of_kind`, and `assert_single_fragment` encode the preconditions for those typed extractions.

## Dependencies
Direct includes are `rust-ast.h` and `rust-system.h`. Through them the file depends on `SingleASTNode`, `Expr`, `Type`, `Pattern`, `Token`, `ASTVisitor`, `MacroInvocData`, `location_t`, `tl::optional`, and frontend diagnostic/assert support.

## Integration points
The file is tightly integrated with builtin macro transcribers, as shown by `MacroTranscriberFunc`. Its fragment wrapper also connects macro output to generic AST visitors and to token-based reconstruction or debugging. Because it stores normal AST nodes, later frontend passes can consume expansion results without special-case representations beyond the fragment wrapper itself.

## Risks
The header’s own comments acknowledge that the representation is “really annoying” because macros can expand to almost anything. That means the abstraction is necessarily broad and somewhat awkward. The use of tagged node wrappers instead of a common base class avoids inheritance costs, but it shifts complexity into `SingleASTNode` handling and fragment shape validation. Callers must also reason separately about `kind`, `nodes`, and `tokens`.

## Test/build signals
The include guard and narrow enum surface are straightforward build signals. The presence of explicit typed extractors and a dedicated macro transcriber function type indicates this header is a stable contract for expansion code, but there are no local tests or compile-time checks beyond what downstream use provides.
