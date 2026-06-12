# Research: sources/gcc/gcc/algol68/a68-parser-scanner.cc

## Purpose

`a68-parser-scanner.cc` is the Algol 68 lexical analyser and source preprocessor for this frontend. It reads a source file, injects synthetic prelude/postlude lines, expands `include` pragmats, tokenizes according to the selected stropping regime, captures comments and pragmats as node metadata, and builds the initial linear parse-node stream that later parser stages consume.

## Important APIs and Data Structures

The phase entry point is `a68_lexical_analyser(const char *filename, bool *empty_program)`.

Important helpers and structures include:

- source buffering helpers: `read_source_file`, `append_source_line`, `append_environ`, `concatenate_lines`,
- include handling: `next_preprocessor_item`, `find_include_file`, `include_files`,
- pragment scanning: `skip_string`, `skip_comment`, `skip_pragmat`, `pragment`,
- token recognition: `get_next_token`, `get_format_item`, `is_decimal_point`, `is_exp_char`, `is_radix_char`,
- recursive token stream construction: `tokenise_source`.

The main data structures are:

- `LINE_T`: linked list of source lines, including injected `prelude` and `postlude` pseudo-files,
- `NODE_T`: token nodes with `ATTRIBUTE`, `NSYMBOL`, location data, optional `GINFO`, and attached comment/pragmat payloads,
- parser-global buffers in `A68_PARSER(scan_buf)` and state fields in `A68_JOB`,
- keyword and token tables accessed through `A68(top_keyword)` and `A68(top_token)`.

## Control Flow

`a68_lexical_analyser` first calls `read_source_file`, which:

1. opens and validates the source file,
2. allocates the scanner buffer based on file size,
3. prepends synthetic prelude lines and appends synthetic postlude lines depending on stropping mode,
4. reads the whole file into memory,
5. splits it into linked `LINE_T` nodes,
6. concatenates lines ending in backslash-newline,
7. repeatedly expands `include` pragmats by splicing included files into the line list.

Tokenization then starts with `tokenise_source`. That function repeatedly calls `get_next_token`, maps the scanned text to keywords or identifiers according to UPPER or SUPPER stropping, folds special cases such as `GO` + `TO` into `GOTO`, and allocates a `NODE_T` for each emitted token.

`get_next_token` is the scanner's main recognizer. It handles:

- format-mode tokens and static replicators,
- bold tags and identifiers under both stropping regimes,
- integer, real, and radix/bits denotations,
- strings and format literals,
- single-character punctuation and compound operator tokens,
- comments and pragmats indirectly via keyword recognition in `tokenise_source`.

Comment and pragmat payloads are not emitted as standalone nodes. Instead, `pragment` scans their full text and `tokenise_source` attaches the resulting strings to the next real token via `NCOMMENT(...)` or `NPRAGMAT(...)`.

The tokeniser is recursive because format text and nested clauses alter the lexical context. `tokenise_source` descends when it sees `FORMAT_DELIMITER_SYMBOL` or clause openers and returns on matching closers.

At the end, `a68_lexical_analyser` determines whether the user file was effectively empty, strips synthetic prelude/postlude tokens for prelude packets, frees the scan buffer, and returns success.

## Dependencies

This file depends on:

- `a68.h` and `a68-pretty-print.h` for parser globals, node allocation, keyword tables, diagnostics, and formatting helpers,
- GCC diagnostics and vector support via `diagnostic.h`, `vec.h`, and `options.h`,
- filesystem helpers such as `fstat`, `access`, `lrealpath`, `ldirname`, and `lbasename`,
- job-level configuration including stropping mode, bracket behavior, include paths, and strictness.

It also depends on the standard environment indirectly because keyword detection uses the shared keyword table already prepared elsewhere.

## Integration Points

This scanner is the true front door for the Algol 68 parser pipeline.

- The later parser consumes the linked `NODE_T` token stream built here.
- `a68-parser-pragmat.cc` relies on `NPRAGMAT` payloads recorded here for non-include pragmats.
- Mode, scope, and lowering phases rely on source locations and attached comments/pragmats preserved on nodes here.
- Prelude packet handling depends on this file's synthetic prelude/postlude injection and later removal logic.

Its include processing also links the frontend to command-line include path configuration through `A68_INCLUDE_PATHS`.

## Risks

- The scanner is highly context dependent. Changes to recursive descent around formats or nested clauses can easily shift token boundaries.
- Stropping-mode differences are pervasive. Identifier/keyword classification, bold-tag recognition, and whitespace handling differ materially between UPPER and SUPPER modes.
- Include expansion rewrites the line list in place and intentionally suppresses duplicate includes by filename equality. That is simple, but it can hide path-alias or recursion corner cases.
- Comment and pragmat capture is attached to the following token rather than emitted separately. Token omission or reordering can therefore misplace metadata.
- The file mixes preprocessor-like behavior, lexical analysis, and token-stream postprocessing. A bug in one stage can surface later as what looks like a grammar error.
- The prelude/postlude stripping for prelude packets is explicitly described in the source as crude. It depends on pseudo-filenames rather than stronger structure.

## Test/Build Signals

Strong signals for this file are:

- correct tokenization under both UPPER and SUPPER stropping,
- coverage for comments, nested comments, pragmats, format texts, strings with break sequences, and radix/bits literals,
- successful include resolution relative to the current file and `-I` search paths,
- detection of empty input, invalid characters, malformed strings/comments/pragmats, and malformed operators,
- correct preservation of source locations and attached comment/pragmat metadata for downstream diagnostics.
