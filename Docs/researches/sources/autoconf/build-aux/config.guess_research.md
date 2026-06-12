# Research: sources/autoconf/build-aux/config.guess

## Purpose

`config.guess` detects the current machine and operating-system combination and prints a canonical GNU configuration triplet or quadruplet. It is a standard Autoconf auxiliary script used during `configure` to infer the build system when the user does not specify one explicitly.

## Important APIs/Data Structures

The script revolves around environment probes such as `UNAME_MACHINE`, `UNAME_RELEASE`, `UNAME_SYSTEM`, `UNAME_VERSION`, and the output variable `GUESS`. `set_cc_for_build` is the main helper function; it allocates a temporary directory, selects or synthesizes `CC_FOR_BUILD`, and enables compile-based fallback detection. The huge `case` tables are effectively the core data structure, mapping `uname` combinations to canonical triples. The later embedded C program written into `$dummy.c` is another fallback API for obscure platforms where `uname` alone is insufficient.

## Control Flow

The script parses `--help`, `--version`, and `--time-stamp`, rejects extra arguments, and clears any inherited `GUESS`. It optionally extends `PATH` for Pyramid OSx. It collects `uname` fields, then on Linux/GNU systems runs preprocessor heuristics plus `ldd --version` checks to infer the libc flavor. A large ordered `case` statement tries to map the `uname` tuple directly to a canonical system name. If a match is found, it prints the guess and exits. Otherwise it calls `set_cc_for_build`, emits a portable C probe program to `$dummy.c`, compiles and runs it, and uses that result if available. If all strategies fail, it prints detailed diagnostics, upgrade advice for `config.guess` and `config.sub`, and additional environment data for bug reports before exiting with status 1.

## Dependencies

`config.guess` depends on a Bourne-compatible shell, `uname`, `sed`, `grep`, `mktemp` or a fallback temp-directory strategy, a working C compiler for some platforms, and various optional OS-specific commands such as `ldd`, `hostinfo`, `sysctl`, `arch`, and `oslevel`. It assumes `config.sub` is the canonicalization companion script but does not invoke it directly.

## Integration Points

The script is typically installed or copied into package build trees and invoked by generated `configure` scripts. In this repository it is also one of the files refreshed by `build-aux/fetch.pl`. Its error path explicitly references `config.sub`, emphasizing that the pair must be kept synchronized for new platform support.

## Risks

The main risk is stale platform knowledge: the detection logic is an enormous ordered table that can miss new kernels, CPU names, or libc variants. Some paths require a compiler, and the script explicitly warns that MIPS Linux may be under-detected without one. Because matching order is significant, local modifications can easily introduce regressions. Temporary-directory creation also has portability and security sensitivity, which is why the script contains layered fallbacks and cleanup traps.

## Test/Build Signals

Healthy behavior is a single canonical system string on stdout and exit status 0. Regression signals include falling through to the final “unable to guess system type” diagnostics, failure to create temp directories, or compile failures in the fallback probe path. The exposed timestamp and version options also provide a build-time signal about whether the packaged copy is current enough for modern systems.
