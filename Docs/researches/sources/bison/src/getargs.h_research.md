# Research: sources/bison/src/getargs.h

- Purpose: Declares command-line parsing state, option-driven global flags, language metadata, and helper APIs used both by option parsing and grammar directives.
- Important APIs/data structures: Priority enum `{command_line_prio, grammar_prio, default_prio}`; global flags such as `header_flag`, `graph_flag`, `html_flag`, `xml_flag`, `no_lines_flag`, `token_table_flag`, `yacc_loc`, `update_flag`, `color_debug`, `glr_parser`, `nondeterministic_parser`; `struct bison_language`; enums `report`, `trace`, `feature`; globals `skeleton`, `language`, `report_flag`, `trace_flag`, `feature_flag`; functions `getargs`, `language_argmatch`, `skeleton_arg`, `set_yacc`, `tr`.
- Control flow: The header establishes a shared configuration surface that `getargs.c` populates from CLI options and that other modules consult during initialization, reporting, and code generation.
- Dependencies: `location.h`.
- Integration points: Tightly coupled with `files.c`, `complain.c`, closure tracing, conflict reporting, and output generation.
- Risks: Heavy reliance on mutable globals means subsystem behavior changes implicitly with option parsing order and directive precedence.
- Test/build signals: The enums and globals map directly to user-visible CLI switches, so CLI regression tests effectively verify this contract.
