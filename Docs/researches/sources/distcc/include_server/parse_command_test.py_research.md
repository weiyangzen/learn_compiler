# Research: sources/distcc/include_server/parse_command_test.py

## Purpose
This unittest module verifies both halves of command parsing: shell-like tokenization and extraction of preprocessor-relevant arguments into indexed search-path structures.

## Important APIs/Data Structures
- `ParseCommandUnitTest`
- Direct test targets:
  - `_SplitMacroArg`
  - `ParseCommandLine`
  - `ParseCommandArgs`
  - `cache_basics.RetrieveDirectoriesExceptSys` via a local helper
- A stubbed `compiler_defaults` object with:
  - `SetSystemDirsDefaults(...)`
  - `system_dirs_default`
  - `system_dirs_default_all`

## Control Flow
`setUp()` creates fresh cache objects and injects a mock compiler/sysroot pair into a stub compiler-defaults object. Tests then:
1. Validate `_SplitMacroArg()` behavior around missing and repeated `=`.
2. Check quoted and escaped tokenization in `ParseCommandLine()` plus error cases for malformed quoting.
3. Parse a synthetic compile command containing `--sysroot`, `-isystem`, `-I`, `-iquote`, `-include`, `-Wa,...`, linker noise, and `-o`, then verify normalized quote dirs, angle dirs, forced include files, and source filename.
4. Assert `-I-` is rejected.
5. Parse a more realistic long compile command to verify directory ordering and translation-unit detection.

## Dependencies
- Local modules: `basics`, `cache_basics`, `parse_command`
- Stdlib: `os`, `time`, `shutil`, `tempfile`, `unittest`

## Integration Points
- Demonstrates the contract `ParseCommandArgs()` must satisfy for downstream include analysis: ordered quote dirs, ordered angle dirs, normalized include filenames, and a valid translation unit.
- The stubbed compiler-defaults object isolates parser behavior from actual compiler probing.

## Risks
- Because compiler defaults are stubbed out, this test does not verify interaction with real compiler output parsing.
- The assertions encode a specific path-normalization policy, including stripping system directories via `RetrieveDirectoriesExceptSys`; changes there will propagate into many expectations.

## Test/Build Signals
- Primary direct regression signal for option parsing correctness.
- Especially useful for guarding tricky option forms such as concatenated `-includefoo.h`, `-Wa,[file.s]`, and quoted shell fragments.
