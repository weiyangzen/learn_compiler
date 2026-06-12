# Research: sources/bison/src/files.h

- Purpose: Declares shared file-name state and helper routines for generated outputs, path mapping, package data discovery, and safer file I/O.
- Important APIs/data structures: Globals for requested and computed output names such as `spec_outfile`, `parser_file_name`, `spec_verbose_file`, `spec_graph_file`, `spec_html_file`, `spec_xml_file`, `spec_header_file`, `dir_prefix`, `grammar_file`, and `all_but_ext`; APIs `pkgdatadir`, `m4path`, `compute_output_file_names`, `output_file_names_free`, `output_file_name_check`, `unlink_generated_sources`, `xfopen`, `xfclose`, `xfdopen`, `map_file_name`, `add_prefix_map`.
- Control flow: Options populate the `spec_*` globals, file-name computation derives defaults and validates collisions, and later phases use the helpers for opening or deleting generated files.
- Dependencies: `location.h` and `uniqstr.h`.
- Integration points: Used by CLI parsing, diagnostics, fix-it rewriting, code generation, and M4 invocation.
- Risks: The interface exposes many mutable globals, so call ordering matters and repeated computation must be paired with cleanup.
- Test/build signals: File-name collision checks and source-file unlinking provide concrete operational signals when option combinations are invalid or generation is aborted.
