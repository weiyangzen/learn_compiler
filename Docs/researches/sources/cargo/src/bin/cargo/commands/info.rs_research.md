# Research: sources/cargo/src/bin/cargo/commands/info.rs

## Purpose
This file implements `cargo info`, which queries package metadata from a registry or index and prints human-oriented package information.

## Important APIs/data structures
The key APIs are `cli()` and `exec`. `PackageIdSpec::parse` is the important parser because it validates the requested package spec before passing it into `cargo::ops::info`.

## Control flow
`exec` reads the required package argument, parses it into a `PackageIdSpec`, tracks whether `--registry` or `--index` were explicitly supplied, resolves the registry/index choice, and then calls `ops::info`.

## Dependencies
It depends on `cargo::ops::info`, `cargo_util_schemas::core::PackageIdSpec`, and command-prelude helpers for registry/index CLI parsing.

## Integration points
This command is a thin adapter over Cargo’s registry-query logic. The explicit-registry boolean is an integration detail that lets downstream logic distinguish defaults from user-selected sources.

## Risks
The main risk is user-facing parsing and source selection behavior, especially for ambiguous or invalid package specs. Since it queries registries, availability and configuration of remote sources are also significant.

## Test/build signals
There are no local tests. The primary signals are typed spec parsing and successful delegation to `ops::info`.
