# Research: sources/gcc/gcc/go/gofrontend/lex.h

## Purpose
`lex.h` defines the public lexer contract for the gccgo frontend. It centralizes the token model, keyword and pragma enums, and the `Lex` interface used by the parser to read Go source while also retrieving side-channel metadata extracted from comments.

## Important APIs and Data Structures
- `enum Keyword` lists all reserved words plus `KEYWORD_INVALID`. The comment explicitly requires the enum order to match `Keywords::mapping_` in `lex.cc`, making this enum part of a cross-file lookup contract.
- `enum GoPragma` defines bit flags for function/type directives such as `GOPRAGMA_NOSPLIT`, `GOPRAGMA_NOINLINE`, `GOPRAGMA_NOWRITEBARRIER`, `GOPRAGMA_UINTPTRESCAPES`, and `GOPRAGMA_NOTINHEAP`.
- `class Token` models every lexical result. `Classification` distinguishes invalid, EOF, keyword, identifier, string, operator, character, integer, float, and imaginary tokens. Static factory helpers construct tokens with the appropriate payload type and source `Location`.
- `Token` accessors expose typed payloads: `keyword()`, `identifier()`, `is_identifier_exported()`, `string_value()`, `character_value()`, `integer_value()`, `float_value()`, `imaginary_value()`, `op()`, `is_keyword()`, and `is_op()`.
- The `Token` union stores either a `Keyword`, `Operator`, a raw `std::string*`, a struct containing identifier pointer plus export bit, or GMP/MPFR numeric values.
- `class Lex` is the stateful lexer. Public methods include `next_token()`, `extern_name()`, `get_and_clear_pragmas()`, `get_and_clear_linknames()`, `has_embeds()`, `get_and_clear_embeds()`, and `clear_embeds()`.
- `Lex::Linkname` and `Lex::Linknames` capture `//go:linkname` directives as a map from internal Go name to external linkage metadata.
- Public static helpers expose shared lexical predicates and conversions: `is_exported_mangled_name`, `is_exported_name`, `is_invalid_identifier`, `append_char`, `fetch_char`, `is_unicode_space`, and `hex_val`.

## Control Flow
This header does not implement scanning, but it defines the lifecycle that the implementation must honor. A caller constructs `Lex` with an input filename, a `FILE*`, and a `Linemap*`, repeatedly calls `next_token()` until EOF, and periodically drains side channels for directives or pragmas attached to upcoming declarations.

The header also encodes token ownership flow. Tokens are created through classification-specific factory helpers rather than public constructors, copied through a custom copy constructor and assignment operator, and destroyed through `~Token()`. Because the factories initialize distinct union members depending on classification, all implementation paths in `lex.cc` must keep `classification_` aligned with the active payload.

## Dependencies
- Includes `mpfr.h`, which in turn implies MPFR support for floating/imaginary literal tokens.
- Includes `operator.h` because tokens expose the `Operator` enum directly.
- Includes `go-linemap.h` for `Location` and `Linemap`.
- Uses GMP integer types (`mpz_t`) in the public token API even though GMP headers likely arrive through transitive includes from the frontend support headers.
- Uses STL containers and strings in the public interface: `std::string`, `std::map`, and `std::vector`.

## Integration Points
- Parser code depends on `Token` classification and the `Operator`/`Keyword` enums to drive grammar decisions.
- Frontend declaration handling consumes `extern_name`, pragma bits, `Linknames`, and embed patterns after lexing directive comments.
- Name/export logic elsewhere in the frontend can call `is_exported_name` or `is_exported_mangled_name` without reimplementing Unicode-uppercase handling.
- `append_char` and `fetch_char` expose common UTF-8 helpers that can be reused by other frontend components needing the lexer’s exact encoding behavior.
- `Location` and `Linemap` coupling means every token returned by this API is already source-mapped for downstream diagnostics.

## Risks
- The union stores raw pointers to heap-allocated `std::string` objects, making `Token`’s memory discipline fragile and dependent on the implementation in `lex.cc`. Misaligned copy/destruction logic would leak or double-handle payloads.
- The enum-order dependency between `Keyword` and `lex.cc`’s keyword table is non-local and easy to break during maintenance.
- `GoPragma` is a bitmask ABI within the frontend. Adding or reordering bits impacts every consumer that interprets pragma flags.
- The header exposes low-level numeric types (`mpz_t`, `mpfr_t`) directly, so any downstream code including this file inherits those library constraints and calling conventions.
- `Linknames* get_and_clear_linknames()` transfers a raw pointer, not an owning smart pointer, so ownership expectations must be respected by callers.

## Test and Build Signals
- Any build of code including this header must link against GMP/MPFR and compile as C++ with the frontend support headers available.
- The header is assert-heavy by design: many accessors assume classification correctness and will trip `go_assert` in debug/assert-enabled builds if tokens are misused.
- The exposed surface suggests unit or parser-level tests should cover token factories, pragma accumulation, linkname capture, embed capture, export detection, and location propagation, although no tests are declared here.
