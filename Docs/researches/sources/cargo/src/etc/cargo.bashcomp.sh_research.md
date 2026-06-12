# Research: sources/cargo/src/etc/cargo.bashcomp.sh

## Purpose
This shell script implements Bash completion for the `cargo` command. It recognizes global options, subcommands, option-specific value domains, target/test/example names from the local manifest, installed targets/toolchains, and forwards completion to `cargo-<subcommand>` helpers when supported by newer bash-completion releases.

## Important APIs/Data Structures
- `_cargo()`: main completion function registered through `complete -F _cargo cargo`.
- Static option groups such as `opt_common`, `opt__build`, `opt__test`, `opt__run`, and many others keyed by subcommand.
- `__cargo_commands_cache` plus `_ensure_cargo_commands_cache_filled()`: caches output of `cargo --list`.
- `_locate_manifest()`: resolves the active manifest path with `cargo locate-project --message-format plain`.
- `_get_names_from_array()`, `_bin_names()`, `_test_names()`, `_benchmark_names()`, `_get_examples()`: derive completion candidates from the local manifest/filesystem.
- `_get_targets()`: lists installed Rust targets from `rustup` or `rustc`.
- `_toolchains()`: builds `+toolchain` completion candidates from `rustup toolchain list`.

## Control Flow
`_cargo` begins by asking bash-completion for the current token context, then scans `words` to find the real Cargo subcommand while skipping leading `-` or `+toolchain` style options and option arguments like `--color` or `--config`. It separately finds the position of a `--` separator so it can switch into "pass-through" completion mode for libtest arguments or filenames after the separator.

Before the command or at the command position, completion offers global options, toolchains, option values for `--color`/`--config`, or the cached subcommand list from `cargo --list`. After the command, it dispatches on the previous token for value completions such as VCS backends, message formats, manifest files, target names, and manifest-derived bins/tests/benches/examples. If a subcommand-specific option list variable exists, it completes from that list; otherwise, on modern bash-completion it temporarily rewrites `COMP_WORDS[cmd_i]` to `cargo-$cmd` and forwards completion to the subcommand's own completer, falling back to filename completion when forwarding is unavailable.

## Dependencies
- Bash completion environment functions such as `_get_comp_words_by_ref`, `_filedir`, and `_comp_command_offset`.
- External tools: `cargo`, `awk`, `rustup`, `rustc`.
- Filesystem and manifest parsing through shell string processing rather than TOML parsers.

## Integration Points
- Installed into shell environments to provide interactive completion for Cargo itself.
- Reads live Cargo command metadata via `cargo --list` and current-project metadata via `cargo locate-project`.
- Uses filesystem scanning of `examples/*.rs` and manifest block parsing to expose project-local targets without invoking Cargo for every category.
- The `--vcs` completions mirror the VCS choices supported by Cargo project-creation flows.

## Risks
- The script encodes many option lists manually. When Cargo CLI flags change, completion can drift stale unless this file is updated in lockstep.
- Manifest parsing for `[[bin]]`, `[[test]]`, and `[[bench]]` is line-oriented shell logic, so unusual formatting or TOML constructs may defeat completion discovery.
- Forwarding to `cargo-$cmd` completers mutates `COMP_WORDS` in place and depends on bash-completion version checks; portability bugs here would show up only in certain shell environments.
- The script assumes helper commands like `rustup` or `cargo locate-project` are available and well-behaved; failures generally degrade completion silently.

## Test/Build Signals
- The opening `shopt -s extglob` note explicitly documents compatibility with older Bash versions such as macOS's Bash 3.2.
- There are no inline shell tests here.
- Runtime behavior depends on shell environment and installed tooling, so practical validation usually comes from manual or integration testing in real shells rather than unit tests.
