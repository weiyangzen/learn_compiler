# Research: sources/cmake/Auxiliary/vim/extract-upper-case.pl

## Purpose
- This Perl generator script scrapes CMake help output and emits Vim syntax definitions. Its role is tooling support rather than runtime build logic.

## Important APIs/Data Structures
- Core subroutines: `extract_upper, print_list`
- In-memory collections include arrays/hashes such as `variables, commands, properties, modules, languages, generator_expr, json_files, keyword_hi, and 5 more`
- Relies on CMake help output as its effective API surface, then rewrites `cmake.vim.in` placeholders into a generated syntax file.

## Control Flow
- The script shells out to `cmake --help-*` commands, accumulates variables/commands/properties into Perl arrays and hashes, enriches them from local JSON module metadata, then streams a template into a generated Vim syntax file.
- `extract_upper` filters candidate keywords and `print_list` formats them into Vim syntax blocks, so generation is a scrape-transform-render pipeline.

## Dependencies
- Perl runtime dependencies include `strict, warnings, POSIX qw(strftime), JSON, File::Basename`
- At execution time it depends on `cmake --help-*` output and on adjacent Vim template/module files being present.

## Integration Points
- Integrates the CMake documentation surface with Vim syntax highlighting generation so editor support tracks actual commands, variables, modules, and properties.

## Risks
- This generator scrapes human-oriented help text, so format changes in CMake's help output or missing local JSON metadata can produce incomplete Vim syntax tables.

## Test/Build Signals
- The build signal is a successful generator run that emits `syntax/cmake.vim` without errors and includes current command/module/property lists.
