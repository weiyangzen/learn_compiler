# Research: sources/gcc/gcc/config/bfin/print-sysroot-suffix.sh

## Purpose
This shell script generates a `SYSROOT_SUFFIX_SPEC` definition for Blackfin multilib sysroots. It inspects the actual sysroot directory tree and emits only the suffix mappings whose multilib directories exist.

## Important APIs/Data Structures
- Inputs are positional shell arguments: target `sysroot`, `MULTILIB_MATCHES`, and `MULTILIB_OPTIONS`.
- The script builds a `substs` sed-expression list that maps canonical option names, then expands aliases from `MULTILIB_MATCHES`.
- The final emitted artifact is C preprocessor text:
  - `#undef SYSROOT_SUFFIX_SPEC`
  - `#define SYSROOT_SUFFIX_SPEC "..."`

## Control Flow
- `set -e` causes the script to stop on the first failing command.
- It first tokenizes `MULTILIB_OPTIONS` and creates substitution rules for canonical option strings.
- It then rewrites those substitution rules using `MULTILIB_MATCHES` aliases.
- For each option combo, it checks whether the corresponding subdirectory exists under the sysroot.
- Only existing directories contribute `%{pattern:/dir}` fragments, which are concatenated into the final spec string.
- If no usable directories are found, the script emits nothing.

## Dependencies
- Uses standard POSIX shell tools: `tr`, `sed`, `test`, `echo`, and `eval`.
- Depends on GCC configure/build machinery passing correctly encoded `MULTILIB_MATCHES` and `MULTILIB_OPTIONS`.
- Assumes directory names are derived by stripping `mcpu=` from options.

## Integration Points
- Invoked during toolchain configuration or build logic to synthesize a target header fragment.
- Its output is intended to be compiled into Blackfin driver configuration so runtime sysroot selection follows installed multilibs.
- Couples GCC multilib metadata to the actual layout of the target sysroot.

## Risks
- The script relies heavily on `eval sed $substs`; malformed option strings could break quoting or substitution behavior.
- Directory naming is policy-laden and tied to `mcpu=` stripping; changes in multilib naming conventions require matching script updates.
- Silent no-output behavior can mask missing sysroot layouts until later driver tests.

## Test/Build Signals
- Build validation should compare emitted `SYSROOT_SUFFIX_SPEC` against known multilib layouts for several sysroots.
- Negative tests should cover absent directories and alias-heavy `MULTILIB_MATCHES`.
- Shell-level regression tests should verify the script exits cleanly and emits deterministic output for stable inputs.
