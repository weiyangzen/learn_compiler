# Research: sources/distcc/packaging/RedHat/conf/commands.allow.sh

## Purpose
`commands.allow.sh` is a sourced configuration helper for Red Hat style distccd service startup. It generates the command whitelist file used by distccd’s command-filtering feature and exports the matching environment variables expected by the init script.

## Important APIs/Data Structures
- Tunable shell variables:
  - `numwords=1`, which controls how many trailing command words distccd should match.
  - `allowed_compilers`, a multiline shell string listing compiler paths and glob patterns.
- Input contract: the caller must provide `CMDLIST`, the target path for the generated allowlist file.
- Output contract:
  - `DISTCC_CMDLIST`
  - `DISTCC_CMDLIST_NUMWORDS`

## Control Flow
- The script defines the default allowed compiler list, including concrete binaries like `/usr/bin/gcc` and wildcarded versioned toolchains such as `/usr/bin/*gcc-*`.
- It then checks whether `CMDLIST` is set. If not, it prints an error explaining that the script is meant to be sourced by `/etc/init.d/distcc` and exits with status `1`.
- When `CMDLIST` is present, it writes the compiler list to that file by flattening whitespace and translating spaces into newlines via `tr`.
- Finally it exports the path and matching-word count indirectly by assigning `DISTCC_CMDLIST=$CMDLIST` and `DISTCC_CMDLIST_NUMWORDS=$numwords` in the current shell context.

## Dependencies
- Requires `/bin/sh`, `echo`, `tr`, and shell sourcing semantics.
- Depends operationally on the Red Hat distcc init script understanding this configuration contract and on distccd honoring `DISTCC_CMDLIST` and `DISTCC_CMDLIST_NUMWORDS`.

## Integration Points
- Installed as `%config %{_sysconfdir}/distcc/commands.allow.sh` by the RPM spec’s server package.
- Consumed during service startup to produce the actual `commands.allow` file and environment seen by distccd.
- Its whitelist contents map directly to the command-filter logic referenced in distcc server code (`src/serve.c` per the script comments).

## Risks
- The generated allowlist is security-sensitive. Overly broad wildcard entries can allow unintended compiler executables to run remotely.
- The `echo $allowed_compilers | tr ' ' '\n'` pipeline normalizes on shell word splitting; accidental quoting or unusual whitespace in the variable would affect the resulting file.
- Because the script is sourced, not executed in isolation, unexpected `exit` behavior or variable name collisions in future edits could disrupt the parent init script.

## Test/Build Signals
- Packaging/install success places this file under `/etc/distcc/`.
- Operational validation means sourcing it with `CMDLIST` set should create a newline-delimited allowlist file and leave `DISTCC_CMDLIST`/`DISTCC_CMDLIST_NUMWORDS` bound for the caller.
- A startup failure with “don’t run this script directly” indicates the init-system integration contract was not respected.
