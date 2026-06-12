# Research: sources/distcc/include_server/parse_command.py

## Purpose
This module parses compiler command lines just deeply enough to recover preprocessor-relevant state: translation unit, include search paths, forced-include files, macro definitions from `-D`, language, sysroot, and output-file-derived prefixes.

## Important APIs/Data Structures
- `ParseState`: mutable accumulator for parser output.
- `_SplitMacroArg(arg)`: splits `-DNAME=value` style definitions.
- `ParseCommandLineSlowly(line)`: quote-aware shell-like string splitter.
- `ParseCommandLine(line)`: optimized wrapper that uses `str.split()` when possible.
- `ParseCommandArgs(args, current_dir, includepath_map, dir_map, compiler_defaults, timer=None)`: high-level parser returning `(quote_dirs, angle_dirs, include_files, source_file, source_file_prefix, Dopts)`.
- Option tables:
  - `CPP_OPTIONS_MAYBE_TWO_WORDS`
  - `CPP_OPTIONS_ALWAYS_TWO_WORDS`
  - `CPP_OPTIONS_APPEARING_AS_ASSIGNMENTS`
  - `CPP_OPTIONS_ONE_WORD`
  - `CPP_OPTIONS_ONE_LETTER`

## Control Flow
`ParseCommandLine()` first splits a raw shell command string into argv, handling double quotes and escaped quotes. `ParseCommandArgs()` then:
1. Iterates over argv from the compiler onward.
2. Distinguishes non-option filenames from option forms.
3. Dispatches recognized options through predeclared action tables, including concatenated and two-word variants.
4. Ignores many non-preprocessor options deliberately so filename detection still works.
5. Validates that exactly one translation unit was found and derives `source_file_prefix` from `-o` or the source suffix.
6. Infers language from `-x` or the translation unit extension.
7. Calls `compiler_defaults.SetSystemDirsDefaults()` for `(compiler, sysroot, language)`.
8. Normalizes and indexes quote dirs, angle dirs, and forced include files, injecting compiler-default system dirs unless `-nostdinc` was present.
9. Returns indexed search paths plus raw `-D` option fragments.

## Dependencies
- Local modules: `basics`, `cache_basics`
- Stdlib: `re`, `os`, `sys`, `glob`

## Integration Points
- `include_analyzer.py` uses `ParseCommandArgs()` at the start of every compilation request.
- `compiler_defaults.py` is invoked from here to populate built-in system directories.
- The returned `Dopts` feed command-line macro insertion in `include_analyzer_memoizing_node.py`.

## Risks
- Parsing is intentionally incomplete; unsupported options raise `NotCoveredError` only for a small set, while many unknown flags are silently ignored.
- The shell parser rejects single quotes and only partially models shell tokenization, so some real-world compile commands will fall back to local preprocessing.
- Filename detection assumes exactly one translation unit; commands with multiple source files are out of scope.

## Test/Build Signals
- `parse_command_test.py` directly validates both shell splitting and argument extraction, including sysroot handling, include path ordering, forced includes from `-include` and `-Wa`, and `-I-` rejection.
- `include_analyzer_test.py` and `include_analyzer_memoizing_node_test.py` provide broader integration coverage against real fixture command lines.
