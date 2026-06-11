# Research: sources/bpf-next/tools/lib/python/kdoc/kdoc_parser.py

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/kdoc_parser.py`
Purpose: core kernel-doc parser for C sources, built as a line-driven state machine that extracts comment blocks, prototypes, sections, parameters, and export metadata into `KdocItem` objects. Important symbols: regex tables such as `doc_*`, parser `state`, `KernelEntry` as mutable parse accumulator, and `KernelDoc` methods like `parse_kdoc()`, `dump_function()`, `dump_struct()`, `create_parameter_list()`, and `process_export()`. Dependencies/integration: relies on `kdoc.c_lex.CTokenizer`, `kdoc.kdoc_re.KernRe`, `kdoc.kdoc_item.KdocItem`, transform hooks (`xforms`), and a config object with logging/warning flags; it is the central producer consumed by downstream output layers. Risks/study notes: parsing is regex-heavy and order-sensitive, so unusual C constructs can silently misparse; there is at least one visible typo path (`dump_declaration()` calls `self.emit_message`, but the class defines `emit_msg`), and warnings are buffered on `KernelEntry` until a declaration is emitted or state resets.
