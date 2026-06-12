# Research: sources/flex/src/scan.l

## Purpose
This file is the flex-generated scanner specification for parsing flex source files themselves. It tokenizes declarations, `%option` lines, regular-expression syntax, code blocks, comments, section boundaries, and action bodies, while also buffering verbatim output fragments for the generated scanner.

## Important APIs/Data Structures
- Generated scanner entry:
  - `flexscan()` via `YY_DECL`
- Custom helper functions declared in the file:
  - `context_call`
  - `context_member`
- Major start conditions:
  - `INITIAL`
  - `OPTION`
  - `SECT2`, `SECT2PROLOG`, `SECT3`, `SECT3_NOESCAPE`
  - `COMMENT`, `CODE_COMMENT`, `CODEBLOCK`, `ACTION`, `QUOTE`, `FIRSTCCL`
- Key shared globals/macros:
  - `linenum`, `sectnum`, `nmstr`, `nmval`
  - `ACTION_ECHO`, `START_CODEBLOCK`, `END_CODEBLOCK`
  - `tablesverify`, `tablesext`, `trlcontxt`

## Control Flow
1. In `INITIAL`, the scanner handles section 1 directives such as `%s`, `%x`, `%option`, `%top`, `%{`, and the first `%%` boundary.
2. In `OPTION`, it interprets `%option` keywords directly into `ctrl`/`env` fields or returns typed tokens like `TOK_OUTFILE`, `TOK_PREFIX`, and `TOK_NUMERIC`.
3. In `SECT2PROLOG` and `SECT2`, it tokenizes rules, start-condition prefixes, character classes, name definitions, `<<EOF>>`, code actions, and the transition into section 3.
4. Specialized states such as `CODEBLOCK`, `PERCENT_BRACE_ACTION`, `COMMENT_DISCARD`, and `CODEBLOCK_MATCH_BRACE` preserve or discard text while keeping line numbers and quoting rules consistent.
5. Many actions also call `add_action()` or append to `top_buf`, so scanning is interleaved with output capture.

## Dependencies
- Includes `flexdef.h` first and `parse.h`.
- Communicates with the parser through token returns and globals like `yylval`, `nmstr`, and `nmval`.
- Mutates shared generator state in `ctrl`, `env`, tables flags, and scanflag helpers defined elsewhere.

## Integration Points
- This file is the lexical front end for `parse.y`.
- `%option` processing here mirrors the command-line option model defined in `options.c`/`main.c`.
- Name-definition and start-condition references integrate with `sym.c`.
- Action buffering integrates with `misc.c`, while stateful whitespace/comment behavior uses `scanflags.c`.

## Risks
- The scanner mixes tokenization with side effects on generator state and buffered output, so state bugs can corrupt both parsing and generated text.
- Start-condition proliferation makes the state machine complex; unmatched braces or quoting bugs can leak the scanner into the wrong lexical mode.
- `%option` semantics are duplicated here and in CLI handling, creating a synchronization risk.

## Test/Build Signals
- Every `.l` input compiled by flex exercises this file.
- Tests involving `%top`, `%option`, comments, code blocks, `<<EOF>>`, start conditions, character classes, and section-3 escaping are especially relevant.
- The presence of `SECT3_NOESCAPE` and `tables-verify` handling suggests dedicated regression cases for newer or more fragile scanner-source options.
