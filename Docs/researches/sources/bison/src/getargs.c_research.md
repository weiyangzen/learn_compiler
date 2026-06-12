# Research: sources/bison/src/getargs.c

- Purpose: Parses Bison's command line, initializes early color/style behavior, validates option arguments, and populates global configuration used by the rest of the program.
- Important APIs/data structures: Global option flags from the header; `valid_languages[]`; generic flag decoders `flag_argmatch` and `flags_argmatch`; argmatch groups for color/report/trace/feature; `usage`, `version`, `command_line_location`, `getargs_colors`, `skeleton_arg`, `language_argmatch`, `set_yacc`, `tr`, and main entry `getargs`.
- Control flow: `getargs` first scans raw argv for color/style options so early diagnostics render correctly, then uses `getopt_long` to decode operational, diagnostic, parser-tuning, and output-file options, updating globals, registering `%define` values, and finally validating that exactly one grammar file operand remains.
- Dependencies: `complain.h`, `files.h`, `muscle-tab.h`, `output.h`, `uniqstr.h`, `argmatch`, `getopt`, `textstyle`, and translation/error helpers.
- Integration points: Populates the `spec_*` file globals, warning policy, trace/report bits, skeleton/language choices, and `%define` settings consumed throughout the parser generator.
- Risks: Many options have precedence interactions with grammar directives, so the module tracks per-setting priority; some options are handled twice in different phases (`--color`, `--style`) and must remain consistent; incorrect operand counts exit through `usage`.
- Test/build signals: `--help`, `--version`, `--print-localedir`, and `--print-datadir` provide direct smoke-test entry points; diagnostics for invalid languages, malformed `-M`, and operand count mismatches expose parser correctness.
