# Research: sources/cmake/Source/cmParseArgumentsCommand.cxx

- Purpose: Implements `cmake_parse_arguments` by binding user-declared option/single/multi keywords, parsing input, and exporting the result set as makefile variables.
- Important APIs/data structures: Uses `options_map`, `single_map`, `multi_map`, `options_set`, helper functions `EscapeArg`, `JoinList`, `PassParsedArguments`, and a `UserArgumentParser` subclass over `cmArgumentParser<void>`.
- Control flow: The command validates arity, optionally switches into `PARSE_ARGV` mode, binds declared keywords from the first four logical arguments, flattens or reconstructs the remaining argument list, records seen/missing keywords, parses into maps plus `unparsed`, then writes `<prefix>_*` definitions while applying CMP0174 behavior for empty single-value arguments.
- Dependencies: Depends on `cmArgumentParser`, `cmMakefile`, `cmPolicies`, `cmList`, `cmSystemTools`, and `cmDiagnostics`; fatal paths use makefile messages plus `cmSystemTools::SetFatalErrorOccurred`.
- Integration points: Produces definitions like `PREFIX_OPTION`, `PREFIX_UNPARSED_ARGUMENTS`, and `PREFIX_KEYWORDS_MISSING_VALUES` that downstream macros/functions consume.
- Risks: Duplicate keyword declarations only warn, keyword-missing tracking can over-report for repeated single-value keys, and CMP0174 changes whether empty values are preserved or unset, so macro compatibility is policy-sensitive.
- Test/build signals: Tests should cover classic versus `PARSE_ARGV` mode, malformed `ARGC`/`ARGVn`, duplicate keyword warnings, escaping of semicolon-containing values, and CMP0174 OLD/WARN/NEW variable outcomes.
