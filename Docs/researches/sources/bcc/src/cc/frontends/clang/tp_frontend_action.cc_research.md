# Research: sources/bcc/src/cc/frontends/clang/tp_frontend_action.cc

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/frontends/clang/tp_frontend_action.cc`
Purpose: pre-pass frontend that auto-generates tracepoint argument structs for functions whose parameters are `struct tracepoint__<category>__<event> *`. Important logic is `_is_tracepoint_struct_type()` for lightweight parsing of the type name, `GenerateTracepointStruct()` reading the tracepoint `format` file via `tracepoint_format_file()`, and `TracepointTypeVisitor::VisitFunctionDecl()` inserting the generated struct before the function definition. Dependencies are Clang AST/Rewriter APIs, filesystem input streams, and helper functions from `common.h` such as `parse_tracepoint`. Integration role: `loader.cc` runs this before the main BCC rewriter so later passes see concrete struct definitions. Risk: matching is string-based rather than semantic, and missing/unreadable tracepoint format files quietly return empty inserted text.
