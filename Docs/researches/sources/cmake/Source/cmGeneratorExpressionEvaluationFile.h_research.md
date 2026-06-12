# Research: sources/cmake/Source/cmGeneratorExpressionEvaluationFile.h

## Purpose
This header declares the object responsible for evaluating generator expressions into concrete output files, including support for conditional generation, relative path policy handling, newline control, and output-file registration.

## Important APIs/Data Structures
- Constructor parameters capture the full generation contract:
  - `input` and `target`
  - compiled generator expressions for output filename and condition
  - `inputIsContent`
  - newline override string
  - file permissions
  - policy statuses for `CMP0070` and `CMP0189`
- `void Generate(cmLocalGenerator* lg)` is the public execution entry point.
- `std::vector<std::string> GetFiles() const` exposes the list of output files successfully scheduled/written.
- `void CreateOutputFile(cmLocalGenerator* lg, std::string const& config)` predeclares generated output paths for the buildsystem.
- Private helpers:
  - per-config/language `Generate(...)`
  - `GetInputFileName(...)`
  - `GetOutputFileName(...)`
  - `FixRelativePath(...)`
- `enum PathRole { PathForInput, PathForOutput }` selects source-dir vs binary-dir resolution for `CMP0070` NEW behavior.

## Control Flow
The type stores constructor-provided expressions and options immutably, then exposes two operational flows: actual file generation and output-file declaration. Internally, file generation expands across config/language combinations, while path resolution helpers funnel both input and output through a single policy-aware normalization function.

## Dependencies
- `cmGeneratorExpression.h` for `cmCompiledGeneratorExpression`.
- `cmPolicies.h` for policy-status storage.
- `cm_sys_stat.h` for `mode_t`.
- Forward declarations for `cmGeneratorTarget`, `cmLocalGenerator`, and `cm::GenEx::Context`.
- Standard library containers and smart pointers.

## Integration Points
- Higher-level file-generation commands construct this object once the input, output, and condition expressions have already been parsed.
- `cmLocalGenerator` is the main execution dependency for evaluating expressions, resolving targets, and interacting with the buildsystem.
- Returned file paths from `GetFiles()` can be consumed by callers that need to track generated artifacts after evaluation.

## Risks
- The class owns compiled generator expressions via `std::unique_ptr`, so callers must hand off sole ownership correctly.
- State such as `Files`, policy statuses, and permissions is retained on the object; reusing the same instance across multiple unrelated generation phases could accumulate outputs in ways callers may not expect.
- `PathRole` is private, so all path policy decisions are centralized here; any missing role distinction would affect both correctness and diagnostics.

## Test/Build Signals
- The interface implies tests should cover both content-based and file-based input, `CreateOutputFile()` registration, and `GetFiles()` population.
- Because policy statuses are constructor inputs, callers can unit-test old/new behavior without mutating global state.
