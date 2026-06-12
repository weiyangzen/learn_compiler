# Research: sources/gcc/libcpp/include/cpplib.h

## Purpose
`cpplib.h` is the primary public interface of libcpp. It defines the token model, option surface, callback contracts, identifier and macro data structures, diagnostics APIs, charset/display helpers, include/file APIs, and the lifecycle entry points for creating and driving a `cpp_reader`.

## Important APIs/Data Structures
- Token taxonomy is defined by `cpp_ttype` and `TTYPE_TABLE`, covering punctuators, identifiers, literals, pragma tokens, padding, and modern additions like `CPP_EMBED` and user-defined literal token kinds.
- `cpp_string`, `cpp_token`, `cpp_macro_arg`, and `cpp_identifier` define the payload model used by lexical and macro-expansion stages.
- `cpp_options` is the comprehensive configuration object. It captures language mode, warning flags, preprocessing style, charset names, dependency-generation knobs, module/embed support, and target-specific numeric/character properties.
- `cpp_callbacks` is the frontend integration surface. It exposes hooks for line/file changes, include events, macro definition/use, diagnostics, PCH validation/loading, missing-header fallback, suggestion engines, comments, filename remapping, and include translation.
- `cpp_dir` models include-search directories with system-header state, name remapping, optional custom path construction, and duplicate-detection metadata.
- `cpp_macro`, `cpp_hashnode`, and `cpp_hashnode_extra` define macro bodies and identifier-table entries.
- High-level lifecycle APIs include `cpp_create_reader`, `cpp_set_line_map`, `cpp_set_lang`, `cpp_set_include_chains`, `cpp_read_main_file`, `cpp_init_builtins`, `cpp_post_options`, `cpp_finish`, and `cpp_destroy`.
- Operational APIs span token retrieval, macro definition, string/char interpretation, numeric classification, diagnostics emission, include/file queries, comment capture, display-width computation, UTF-8 checks, and range-location helpers.

## Control Flow
- The file itself is declarative, but it outlines libcpp's intended flow:
  1. Create a reader with `cpp_create_reader`.
  2. Configure options, callbacks, and include chains.
  3. Initialize builtins and post-option state.
  4. Read the main file and repeatedly consume tokens through `cpp_get_token`.
  5. Emit diagnostics through the callback or helper wrappers.
  6. Finish dependency output and destroy the reader.
- Inline helpers encode several semantic shortcuts, such as distinguishing user macros, builtin macros, keywords, and function-like macros.
- The API surface also reveals internal subsystem boundaries: files, hashing, lexing, macro handling, expressions, character-set conversion, PCH, and diagnostics are all exposed through separate function families.

## Dependencies
- Directly includes `symtab.h` and `line-map.h`, so the public preprocessor API is coupled to the identifier-table model and source-location machinery.
- Forward declarations connect to `mkdeps`, `rich_location`, `cpp_reader`, `cpp_buffer`, and related implementation classes.
- The header references many nonstandard GCC support macros (`GTY`, diagnostic attributes, XNEWVEC-style allocators through dependent headers) and therefore assumes the GCC/libcpp runtime environment rather than standalone reuse.

## Integration Points
- Front ends embed libcpp almost entirely through this header.
- `files.cc` implements the exported include/file functions declared here.
- `rich-location.h`, `line-map.h`, `mkdeps.h`, and `symtab.h` are companion interfaces that plug directly into the types and callbacks defined here.
- The diagnostics callback takes `rich_location *`, showing that structured source ranges and fix-it hints are a first-class part of the API, not an afterthought.
- Charset and display APIs connect diagnostics rendering to Unicode and location infrastructure.

## Risks
- This header is wide and central. Small structural changes to `cpp_token`, `cpp_macro`, `cpp_hashnode`, `cpp_options`, or `cpp_callbacks` can have repo-wide ABI and behavior impact.
- The option structure is extremely stateful; inconsistent combinations such as language-mode flags, tracking level, dependency style, and charset settings can produce subtle behavior changes.
- The callback surface is powerful but loosely constrained. Front ends can alter include resolution, diagnostics, PCH validation, and macro materialization, so invariants often depend on cooperative clients.
- Many APIs expose raw pointers and lifetime-sensitive data; ownership and reader lifetime must remain disciplined.

## Test/Build Signals
- Because this is a public header, successful compilation of the libcpp clients is itself a major compatibility signal.
- The density of inline helpers, enums, and exported declarations suggests changes should be validated by broad rebuilds, not narrow unit tests.
- The header contains modern language-feature coverage (`#embed`, module directives, user-defined literals, Unicode escape handling), so parser/lexer regression suites are the likely downstream signal even though they are not present in this file.
