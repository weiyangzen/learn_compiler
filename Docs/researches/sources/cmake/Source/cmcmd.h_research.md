# Research: sources/cmake/Source/cmcmd.h

## Purpose
`cmcmd.h` declares the `cmcmd` helper class that backs `cmake -E` style subcommands and a few internal build-time helper entrypoints. It is the narrow public surface for command-dispatch code that lives in `cmcmd.cxx`, exposing one main dispatcher plus specialized helpers for hashing, symlink creation, colored output, link-script execution, Windows CE environment synthesis, preprocessing, LLVM resource compilation, and Visual Studio link wrapping.

## Important APIs/Data Structures
- `class cmcmd`: static-only utility type; there is no instance state.
- `ExecuteCMakeCommand(std::vector<std::string> const&, cm::optional<cm::StdIo::Console>)`: top-level dispatcher for `cmake -E` commands.
- Protected helper entrypoints:
- `HandleCoCompileCommands`: runs auxiliary compile-time tooling before or around a real compiler invocation.
- `HashSumFile`: shared implementation for `md5sum`/`sha*sum` subcommands using `cmCryptoHash::Algo`.
- `SymlinkLibrary`, `SymlinkExecutable`, `SymlinkInternal`: build output symlink management.
- `ExecuteEchoColor`, `ExecuteLinkScript`: build-log and link orchestration helpers.
- `WindowsCEEnvironment`, `RunPreprocessor`, `RunLLVMRC`, `VisualStudioLink`: platform/toolchain-specific wrappers.
- `cmsys::Status`: return type for low-level symlink work so callers can report platform-specific failures.

## Control Flow
`cmcmd.h` itself contains no runtime logic, but it defines a layered flow:
- external code calls `ExecuteCMakeCommand`;
- the dispatcher decides which helper to invoke based on argument shape;
- tool-specific helpers return integer process-style status codes or a `cmsys::Status` that the dispatcher converts into user-facing errors.

## Dependencies
- `cmCryptoHash.h` couples the interface to checksum algorithms.
- `cmsys/Status.hxx` exposes structured system-status reporting.
- `cm::optional` and `cm::StdIo::Console` show that command execution may be console-aware.
- `std::vector<std::string>` is the common argument transport for every command.

## Integration Points
- Included by the CMake executable front-end that implements `-E`.
- Tied to `cmakemain.cxx` and user help text indirectly because adding new helpers requires keeping command tables in sync.
- Cooperates with platform abstractions in `cmSystemTools`, `cmUVProcessChain`, and console/terminal support implemented elsewhere.

## Risks
- The interface is stringly typed: subcommand contracts are positional and easy to break if dispatcher and documentation drift.
- Most helpers return raw `int` statuses, so the semantic meaning of nonzero codes is convention-based rather than type-safe.
- Several APIs are platform-specific, which increases the chance of compile-time divergence behind preprocessor guards.

## Test/Build Signals
- The header depends on broad CMake core infrastructure, so successful compilation is an integration signal for many subsystems.
- Changes here likely require matching changes in `cmcmd.cxx` and the `cmake -E` option table noted in comments there.
- No standalone tests are declared here; validation comes from command-behavior tests and full CMake builds that exercise the exposed entrypoints.
