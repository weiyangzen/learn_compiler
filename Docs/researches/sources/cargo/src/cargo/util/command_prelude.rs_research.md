# Research: sources/cargo/src/cargo/util/command_prelude.rs

## Purpose
This file is Cargo’s CLI construction and argument-decoding toolkit. It provides reusable clap argument builders, command-extension helpers, typed accessors for parsed arguments, compile/new/registry option assembly, manifest discovery, and shell-completion candidate generation.

## Important APIs/Data Structures
- `CommandExt` adds a large library of reusable clap argument patterns for package selection, targets, features, jobs, profiles, registries, and more.
- `ArgMatchesExt` converts parsed clap matches into Cargo domain objects such as `Workspace`, `CompileOptions`, `CliFeatures`, `NewOptions`, and registry selectors.
- Helper constructors `flag`, `opt`, `optional_opt`, `optional_multi_opt`, `multi_opt`, and `subcommand` standardize clap configuration.
- `ProfileChecking` controls which profile names are accepted for different commands.
- Completion helpers like `get_registry_candidates`, `get_feature_candidates`, `get_target_triples`, and `get_pkg_id_spec_candidates` generate `clap_complete::CompletionCandidate` values.
- `CommandInfo` classifies built-in commands, external commands, and aliases.

## Control Flow
- `CommandExt` methods are mostly compositional builders: they attach grouped arguments, hidden compatibility flags, or completion providers to a `clap::Command`.
- `ArgMatchesExt` centralizes parsing of primitive values, paths, flags, profile names, package selections, and targets with Cargo-specific validation and error messages.
- `compile_options` is the main assembly path: it derives package selection, message format, build config, target filters, feature selection, and profile settings from the CLI, then validates optional-argument misuse against the workspace when available.
- `registry_or_index` and `registry` reconcile `--registry` and `--index` with default registry configuration.
- `root_manifest` validates explicit `--manifest-path` values, including embedded script manifests gated by `-Zscript`, otherwise discovers the workspace root from the current directory.
- Completion helpers create a quiet, locked `GlobalContext`, inspect workspace/package/profile metadata, and query `rustup` or `rustc` for target triples as available.
- `ignore_unknown` paper-cuts around clap completion/parser behavior by treating unknown-argument lookup errors as default values.

## Dependencies
- Depends broadly on Cargo core types (`Workspace`, `BuildConfig`, `CompileOptions`, `CliFeatures`, `Profiles`, `Dependency`, `Package`, `TargetKind`, `RegistryOrIndex`, etc.).
- Uses `clap`, `clap_complete`, `cargo_util_terminal`, `home`, `indexmap`, `itertools`, `semver`, and path/manifest utilities.
- Uses `IntoUrl` and registry-name validators when translating CLI registry options.

## Integration Points
- Cargo subcommands build their clap interfaces from these helpers rather than reimplementing argument sets.
- Command execution paths rely on `ArgMatchesExt` to produce domain-specific options for compilation, new-project creation, and registry selection.
- Shell completion quality depends heavily on the workspace and toolchain introspection helpers here.
- Registry-related CLI flags ultimately feed the source/auth/registry stack through `RegistryOrIndex` and registry-name parsing.

## Risks
- This file encodes both public CLI UX and internal option wiring; changes can silently alter command semantics, help text, completions, or validation.
- Completion helpers instantiate workspaces and even invoke external tools (`rustup`, `rustc`), so failures can be environment-sensitive.
- `ignore_unknown` intentionally masks some parser mismatches for completion support; misuse could hide genuine argument-definition/access bugs.
- Profile and message-format parsing include historical compatibility branches that are easy to regress.

## Test/Build Signals
- The file is central to Cargo’s CLI surface, so snapshot/help-text tests, argument-parsing tests, and completion tests are likely important.
- Distinct validation branches for manifest paths, profiles, message formats, target triples, and package selectors suggest wide unit coverage.
- Build impact is broad: compile failures here affect many commands because this prelude is imported throughout Cargo’s CLI layer.
