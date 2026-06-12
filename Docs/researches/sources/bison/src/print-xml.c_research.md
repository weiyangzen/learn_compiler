# Research: sources/bison/src/print-xml.c

## Purpose
`print-xml.c` emits a structured XML report for the generated parser and can optionally convert that XML into HTML through XSLT. It serializes grammar metadata, terminals/nonterminals, automaton states, actions, reductions, solved conflicts, and report metadata in a machine-readable form.

## Important APIs/Data Structures
- Public entry points:
  - `print_xml()`,
  - `print_html()`,
  - formatting helpers `xml_indent`, `xml_puts`, `xml_printf`, `xml_escape_n`, `xml_escape`.
- File-local helpers mirror the report hierarchy:
  - `print_core`, `print_transitions`, `print_errs`, `print_reductions`, `print_actions`, `print_state`, `print_grammar`.
- `no_reduce_set` tracks lookaheads that already have non-reduction actions, matching the text report logic.
- `struct escape_buf` plus `escape_bufs[]` provide reusable buffers for XML escaping without repeated allocation per call.

## Control Flow
- `print_xml()` opens `spec_xml_file`, writes the document header and root element, prints grammar metadata, allocates `no_reduce_set`, iterates across all parser states, frees temporary state, and closes the file.
- `print_grammar()` serializes:
  - grammar rules via `grammar_rules_print_xml`,
  - terminal inventory with token numbers, precedence, associativity, and usefulness,
  - nonterminal inventory with type and usefulness.
- `print_state()` emits one `<state>` subtree containing itemsets, actions, and solved-conflicts markup.
- Reduction serialization mirrors report semantics from `print.c`, preserving enabled/disabled status and default reductions.
- `print_html()` shells out to `xsltproc` with the packaged stylesheet `xslt/xml2xhtml.xsl` to produce `spec_html_file` from the XML output.

## Dependencies
- Uses grammar and automaton infrastructure from `closure.h`, `gram.h`, `lalr.h`, `lr0.h`, `reduce.h`, `state.h`, `symtab.h`, and `tables.h`.
- Depends on output/runtime utilities from `files.h`, `getargs.h`, `execute.h`, `path-join.h`, and `print.h`.
- Relies on `bitset.h` for action conflict bookkeeping and `stdarg.h` for XML formatting helpers.

## Integration Points
- Provides the machine-readable reporting path parallel to `print.c` and `print-graph.c`.
- HTML generation integrates with an external `xsltproc` executable and a packaged stylesheet located under `pkgdatadir()`.
- Consumers outside the C codebase can post-process the XML report for IDEs, tests, visualizers, or documentation.

## Risks
- XML correctness depends on complete escaping of tags, types, filenames, and solved-conflict payloads. Any unescaped content could produce malformed output.
- `print_html()` depends on an external tool at runtime; missing `xsltproc` or stylesheet issues produce complaints rather than graceful in-process fallback.
- The report schema is implicit in code, so downstream consumers can be broken by output shape changes.
- The file uses three rotating escape buffers; callers must not assume escaped string results remain stable across subsequent escape calls.

## Test/Build Signals
- A valid XML document written to `spec_xml_file` is the primary output signal.
- Regression tests should compare structural content for grammar, automaton states, reductions, and usefulness markers.
- HTML generation tests need environment coverage for `xsltproc`; failures are surfaced through the `execute()` status path.
- The shared reduction-report logic should stay semantically aligned with `print.c` so text and XML reports agree on enabled/default reductions.
