# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/install-sh
## Purpose
This file is a portable shell implementation of the classic `install-sh` helper used when a platform cannot rely on a system `install` binary. It supports file installation, directory creation, ownership/mode changes, optional stripping, and copy-on-change semantics.

## Important APIs/Data Structures
The file is organized around shell variables rather than functions. Important state includes `mode`, `mkdir_umask`, `copy_on_change`, `is_target_a_directory`, `src`, `dst`, and the command override variables such as `chownprog`, `chmodprog`, `cpprog`, `mkdirprog`, `mvprog`, `rmprog`, and `stripprog`. Option parsing recognizes the key installation flags `-C`, `-d`, `-g`, `-m`, `-o`, `-p`, `-s`, `-S`, `-t`, `-T`, plus `--help` and `--version`.

## Control Flow
The script starts by defining command defaults and usage text, then enters a `while test $# -ne 0` option parser that updates state based on argv. After parsing, it resolves destination rules, validates whether it is operating in directory-creation mode or file-install mode, installs signal traps for cleanup in the file path, computes a safe umask for temporary copies, then performs the actual mkdir/copy/move/chmod/chown/strip sequence. The flow is imperative and stateful, with branching driven by `-d`, `-t`, `-T`, and `-C`.

## Dependencies
Dependencies are POSIX shell semantics plus a set of external commands that may be overridden through environment variables: `CHGRPPROG` -> `chgrp`, `CHMODPROG` -> `chmod`, `CHOWNPROG` -> `chown`, `CMPPROG` -> `cmp`, `CPPROG` -> `cp`, `MKDIRPROG` -> `mkdir`, `MVPROG` -> `mv`, `RMPROG` -> `rm`. The script also assumes standard utilities such as `test`, `expr`, and signal handling through `trap`.

## Integration Points
`install-sh` is typically invoked by generated build systems when installing files into staging or system prefixes. Inside this bundle it complements the generator-driven Dune flow by covering the deployment side rather than the source-generation side. Its command override mechanism makes it an integration point for distribution packaging, cross-compilation environments, and older Unix variants that need non-default tool paths.

## Risks
Shell portability is the central risk. The script is careful, but subtle differences in `test`, `mkdir`, permissions, signal delivery, or path quoting can still surface on edge platforms. It also carries state across a long imperative path, so rare branches such as backup suffix handling or copy-on-change mode are harder to reason about than the common install path.

## Test/Build Signals
The file advertises `--help` and `--version`, which are quick smoke-test entry points. Its provenance comments and explicit tool-variable overrides are good maintenance signals for packaged build environments. It is standalone and does not depend on project-local functions, which lowers integration risk, but the absence of shell functions means behavior is validated mainly by exercising command-line branches rather than by unit-style decomposition.
