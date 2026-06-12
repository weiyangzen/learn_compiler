# Research: sources/cmake/Source/cmGeneratorTarget_HeaderSetVerification.cxx

## Purpose

This file builds verification targets for header file sets. It can synthesize a dedicated utility or object-library target that compiles generated stub sources including each header, letting CMake validate that public or private header sets are self-contained and compile in the intended language context.

## Important APIs And Data Structures

- `AddHeaderSetVerification`: main entry point that discovers eligible header sets and creates verification targets.
- `GenerateHeaderSetVerificationFile`: filters headers and delegates stub generation.
- `ResolveHeaderLanguage`: chooses a usable language for each header or a cached default for unlanguaged headers.
- `GenerateStubForLanguage`: writes a generated source file that includes the header with IWYU-related annotations.
- Local state includes `defaultLanguage`, the chosen verification target name, and `stubSources`.

## Control Flow

`AddHeaderSetVerification` loops over private and interface verification modes, gated by `VERIFY_PRIVATE_HEADER_SETS` and `VERIFY_INTERFACE_HEADER_SETS`. It filters target types, resolves the selected file sets, enforces CMP0209 behavior for executables with interface headers, and errors if the named header sets do not exist or are not in the requested visibility class.

The implementation evaluates file-set directory and file generator expressions per configuration when needed, then calls `GenerateHeaderSetVerificationFile` for each resolved header. If no stubs are produced, it creates a utility target purely to reserve the expected target name. Otherwise it creates an object library, disables unrelated automation features, links or copies enough properties from the original target to simulate consumer or private compilation, and adds each generated stub source.

## Dependencies

The file depends on file-set metadata and evaluation types such as `cmGeneratorFileSet`, `cmFileSetMetadata`, `cmCompiledGeneratorExpression`, `cmGenEx::Context`, `cmGeneratedFileStream`, `cmTarget`, `cmTargetLinkLibraryType`, `cmPolicies`, and filesystem utilities in `cmSystemTools`.

## Integration Points

- Generated verification targets are inserted back into the local generator via `AddGeneratorTarget`.
- Interface verification links to the original target to inherit usage requirements and trigger generated-header production.
- Private verification copies language-standard and compile-related properties and adds target/codegen dependencies to mimic normal compilation.

## Risks

- Context-sensitive file-set expressions can multiply the number of generated stubs across configurations.
- Wrong default-language inference would make unlanguaged headers compile under the wrong front-end.
- Verification targets intentionally mutate generation state by creating new targets and source files, so ordering matters.

## Test/Build Signals

- Observable outputs include generated stub sources under the binary tree and helper targets named `<target>_verify_*_header_sets`.
- Failure paths include nonexistent header-set names, unsupported executable/interface combinations under CMP0209, and skipped unsupported header languages.
- Policy and feature toggles such as `SKIP_LINTING`, `AUTOMOC`, PCH disabling, and module-scan disabling are concrete generation signals for tests.
