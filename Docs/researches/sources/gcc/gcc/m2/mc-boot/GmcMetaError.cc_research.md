# Research: sources/gcc/gcc/m2/mc-boot/GmcMetaError.cc

## Purpose
`GmcMetaError.cc` is the generated implementation behind mc's higher-level diagnostic templates. It turns compact message patterns plus 1-4 operands into concrete `mcError` objects, optionally chaining a second note/warning, and anchors diagnostics either at the current lexer token or at an explicit token number.

## Important APIs/Data Structures
- `mcMetaError_errorType` distinguishes new errors, new warnings, and chained follow-on diagnostics.
- Public entry points are the `mcMetaError_metaError*`, `mcMetaError_metaErrors*`, `mcMetaError_metaErrorT*`, `mcMetaError_metaErrorsT*`, and `mcMetaError_metaErrorString*` families.
- Internal formatting state flows through `DynamicStrings_String`, `varargs_vararg`, and `mcError_error`.
- Symbol-sensitive emitters such as `doName`, `doQualified`, `doType`, `doDesc`, `doDeclaredDef`, `doDeclaredMod`, and `doUsed` inspect `decl_node` metadata.

## Control Flow
Wrappers first copy C arrays into local buffers, then dispatch to token-aware or string-aware variants. The `T` variants construct a `varargs` bundle and call `doFormat`, which runs a small EBNF-like parser over the template string using `ebnf`, `lbra`, `percenttoken`, `op`, and `then`. Parsed text is accumulated in a `DynamicStrings_String`; diagnostic side effects are created through `doError`. The two-message path uses `wrapErrors` to emit a primary diagnostic and a chained secondary one.

## Dependencies
The module depends heavily on `GmcError` for creating and attaching diagnostics, `GmcLexBuf` for current-token lookup, `Gdecl` and `GnameKey` for symbol descriptions, `GStringConvert` for numeric formatting, `Gvarargs` for operand transport, and `GDynamicStrings`/`GSFIO`/`GFIO` for string and output handling.

## Integration Points
This file sits between semantic analysis and the lower-level diagnostic store. Callers elsewhere in mc can issue richer messages without hand-assembling symbol names, declaration sites, or type descriptions. Its `extern "C"` entry points also make it a stable generated ABI surface for the rest of the bootstrapped compiler.

## Risks
The formatting language is brittle: malformed templates trigger `internalFormat`, which reports an internal compiler error rather than a recoverable user-facing diagnostic. The implementation relies on exact `varargs` arity and operand types, so template/argument drift can corrupt messages or halt execution. The generated parser is large and repetitive, which increases maintenance cost when templates or symbol categories evolve.

## Test/Build Signals
The file is explicitly marked auto-generated from `mcMetaError`. Build integration expects the GNU Modula-2 runtime pieces named in the includes and the `_M2_mcMetaError_init/_fini` hooks. There are no direct unit-test signals in the file; practical validation would come from compiler diagnostics that exercise each placeholder form and chained-message path.
