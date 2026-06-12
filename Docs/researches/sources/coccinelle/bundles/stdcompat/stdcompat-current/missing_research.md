# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/missing

## Purpose
This file is the Automake-provided `missing` wrapper script vendored into the `stdcompat-current` subtree. Its role is not OCaml compatibility directly; instead it provides maintainers with a predictable front-end for absent autotools dependencies during bootstrap or regeneration steps.

## Important APIs/data structures
The script exposes a command-line protocol rather than language-level APIs. Important entry points are the `--is-lightweight`, `--run`, `--help`, and `--version` options, plus the generic `PROGRAM [ARGUMENT]...` execution path. Internal shell functions `program_details` and `give_advice` format tool-specific remediation text for autotools, lexer/parser generators, and documentation builders.

## Control flow
Execution starts with argument validation, then branches on option handling. For normal operation it runs the target program, captures the exit code, short-circuits on success, and only enters its advisory path for tool-not-found or version-mismatch cases. The final branch normalizes the requested program name and prints contextual help to stderr before propagating the original failure code.

## Dependencies
The script depends on a POSIX shell plus common userland utilities such as `sed`, `printf`, and `test`. Its advice text assumes a GNU autotools ecosystem and mentions external packages such as Automake, Autoconf, GNU m4, Perl, Bison, Flex, Help2man, Texinfo, and GNU make.

## Integration points
This file integrates with bootstrap and maintainer workflows that may regenerate configure scripts or parser/lexer outputs inside the vendored package. It is relevant when contributors modify `configure.ac`, `Makefile.am`, `.y`, `.l`, or Texinfo sources and need clearer failure modes on systems missing the expected tools.

## Risks
Because this is a vendored support script, local edits can diverge from upstream Automake behavior and make future refreshes harder. The script also intentionally masks some raw tool failures behind higher-level advice, which is helpful for onboarding but can obscure the exact failing invocation if maintainers are not expecting that wrapper layer.

## Test/build signals
The strongest signal is bootstrap behavior: the script should exit `0` for `--is-lightweight`, pass through successful tool invocations unchanged, and preserve meaningful failure codes for missing or outdated tools. Its presence also signals that at least part of the `stdcompat-current` subtree still expects autotools-style maintenance commands even if day-to-day consumers use pre-generated artifacts.
