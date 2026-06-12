# Research: sources/bison/src/complain.c

- Purpose: Implements command-line warning policy, colored/styled diagnostics, caret output, fix-it integration, and user-facing error/warning formatting.
- Important APIs/data structures: Global state `complaint_status`, `warnings_are_errors`, `warnings_flag`, `errority_flag`, and `errstream`; category tables for `argmatch`; helpers `warning_severity`, `warnings_print_categories`, `error_message`, and public emitters from the header.
- Control flow: Initialization seeds default enabled warning categories, option-decoding helpers update severity and `-Werror` state, `complain`/`subcomplain` compute effective severity, print the location/prefix/message/category markup, optionally show carets, and update global complaint status; special helpers also register fix-its for deprecations and duplicate directives.
- Dependencies: `textstyle`, `argmatch`, `progname`, `files.h` for `pkgdatadir`, `fixits.h`, `getargs.h`, caret/location utilities, and translation helpers.
- Integration points: `getargs` calls `complain_init_color`; downstream modules use warning flags from `conflicts`, parser front-end code uses directive-specific helpers, and `fixits_register` connects diagnostics to source rewriting.
- Risks: The subsystem mixes stdio with styled ostream operations and must flush carefully; category-to-severity composition is nontrivial, especially with `-Werror` overrides; fatal diagnostics exit immediately from within the module.
- Test/build signals: `color_debug` and style classes make rendering behavior inspectable, hyperlinks point to the diagnostics manual, and syntax-error formatting exercises token-list substitution and caret reporting.
