# Research: sources/cmake/Source/cmGeneratorExpressionEvaluationFile.cxx

## Purpose
This implementation backs `file(GENERATE)`-style generator-expression output. It reads literal content or an input file, evaluates generator expressions across configurations and enabled languages, writes deduplicated output files, and registers those outputs with the makefile and global generator.

## Important APIs/Data Structures
- `Generate(cmLocalGenerator* lg)` is the top-level entry point. It loads input content, parses it into a compiled generator expression, then evaluates it for every enabled language and generator configuration.
- `Generate(..., std::string const& config, std::string const& lang, cmCompiledGeneratorExpression* inputExpression, std::map<std::string, std::string>& outputFiles, mode_t perm)` performs one config/language evaluation and writes one output file if enabled by the condition expression.
- `CreateOutputFile(cmLocalGenerator* lg, std::string const& config)` pre-registers generated sources and filename target dependencies without actually writing content.
- `GetInputFileName(...)`, `GetOutputFileName(...)`, and `FixRelativePath(...)` normalize file paths and apply policy `CMP0070`.
- `outputFiles` is a map from output filename to generated content used to catch the same path being produced with different content across evaluation contexts.

## Control Flow
The top-level `Generate()` branches on `InputIsContent`. For file input it records the source as a CMake dependency, optionally inherits file permissions, reads the full file as newline-separated text, and aborts on unreadable input.

It then parses the input content as a generator expression using a fresh `cmGeneratorExpression` seeded with the output expression’s backtrace. After that it enumerates all generator configs and all enabled languages and calls the per-context `Generate(...)`.

The per-context overload builds `cm::GenEx::Context`, applies policy `CMP0189`, and evaluates the condition expression against the resolved target. If the condition evaluates to `"0"`, generation is skipped. If it evaluates to anything other than `"1"`, a fatal error is issued.

For enabled contexts it computes the output path via `OutputFileExpr`, evaluates the content expression, and checks `outputFiles` for duplicate filenames. Identical duplicate content is ignored; conflicting content produces a fatal error because config/language-dependent output for one file is unsafe. Otherwise it registers the output with the makefile, writes the file through `cmGeneratedFileStream` using copy-if-different semantics, preserves or overrides newline style, and applies permissions if requested.

`CreateOutputFile()` separately marks the generated source in the makefile, sets `__CMAKE_GENERATED_BY_CMAKE`, and connects source-sensitive target dependencies discovered by the output filename expression.

## Dependencies
- `cmGeneratorExpression.h` and `cmCompiledGeneratorExpression` for parsing and evaluation.
- `cmGenExContext.h` for config/language evaluation context.
- `cmGlobalGenerator.h`, `cmLocalGenerator.h`, and `cmMakefile.h` for enabled-language discovery, generated-source registration, and dependency tracking.
- `cmGeneratedFileStream.h`, `cmSystemTools.h`, and `cmsys/FStream.hxx` for file IO, permissions, and newline handling.
- `cmPolicies.h` and policy statuses `CMP0070` and `CMP0189`.

## Integration Points
- Called from higher-level `file(GENERATE)` handling to materialize generated files during configuration/generation.
- Uses `FindGeneratorTargetToUse` to bind evaluations to a target context named by `Target`.
- Registers outputs with makefile dependency tracking via `AddCMakeOutputFile`, `AddCMakeDependFile`, and `GetOrCreateGeneratedSource`.
- Connects generated-source filename dependencies through `cmGlobalGenerator::SetFilenameTargetDepends(...)`.

## Risks
- The duplicate-output guard rejects any file whose content varies across config or language. That is intentional, but callers that accidentally include context-sensitive expressions will get a hard failure late in generation.
- Relative path behavior depends on `CMP0070`; `OLD` and `WARN` deliberately preserve historically undefined working-directory-relative behavior.
- Condition expressions must evaluate strictly to `"0"` or `"1"`, so any node returning other truthy strings fails generation instead of being coerced.
- Permissions are copied from the input file only when `Permissions` is initially unset; that makes permission inheritance sensitive to constructor arguments and input readability.

## Test/Build Signals
- Strong test signals include unreadable input files, invalid condition results, conflicting multi-config output, newline normalization, and relative path handling under each `CMP0070` mode.
- `CreateOutputFile()` indicates a build-system integration requirement: generated sources should exist in dependency graphs even when no build rule creates them.
- Platform-specific behavior is concentrated in text-vs-binary newline translation and filesystem permission setting.
