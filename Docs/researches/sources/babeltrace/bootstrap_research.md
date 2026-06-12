# Research: sources/babeltrace/bootstrap

## Purpose
This shell script bootstraps the Autotools build system from a Git checkout. It ensures the `config` auxiliary directory exists and invokes `autoreconf` with strict warning policy.

## Important APIs/data structures
There are no project APIs. The important commands are `mkdir config` when absent and `autoreconf -vif` with warning categories `cross`, `gnu`, `override`, portability checks, syntax, unsupported constructs, and `error`, while excluding obsolete warnings.

## Control flow
The script runs with `set -x`, creates `config` if needed, then executes one `autoreconf` command. Failure of `autoreconf` terminates the script through the shell command status.

## Dependencies
It depends on Autoconf, Automake, Libtool, and the m4 macro files referenced by `configure.ac`. The comment notes that obsolete warnings are not fatal because `AM_PATH_GLIB_2_0` still triggers them.

## Integration points
This script is the entry point before running `./configure` from a checkout. It generates files consumed by the root `Makefile.am`, `include/Makefile.am`, and other configured makefiles.

## Risks
The strict `-W ... error` policy can turn macro portability warnings into bootstrap failures. Missing local macros or unavailable Autotools programs will stop configuration before any compilation begins.

## Test/build signals
A successful run produces or refreshes `configure`, `Makefile.in` files, and auxiliary scripts under `config`. The direct validation signal is `autoreconf` exiting with status 0.
