# Research: sources/automake/m4/runlog.m4

## Purpose
`runlog.m4` defines a small logging wrapper used throughout Automake's configure probes to run commands, capture their status in `ac_status`, and write both the command and result to `config.log`.

## Important APIs/Data Structures
- Public macro: `AM_RUN_LOG(COMMAND)`.
- Uses Autoconf's `AS_MESSAGE_LOG_FD` and the conventional `ac_status` variable.

## Control Flow
- The macro emits the command string to the log descriptor, executes the command in a subshell with stdout/stderr redirected to the same log, stores `$?` in `ac_status`, logs that status, and exits the subshell with the same code.
- It expands inline where called; there is no surrounding cache or message logic by itself.

## Dependencies
- Depends on Autoconf shell/logging variables.
- Used by many other macros such as `make.m4`, `prog-cc-c-o.m4`, `depout.m4`, `lispdir.m4`, and `tar.m4`.
- Has no external tool dependency beyond the command it is asked to run.

## Integration Points
- Provides consistent command logging across Automake's configure probes.
- Makes debugging portability checks easier by standardizing how commands appear in `config.log`.
- Installed as part of the public macro set.

## Risks
- Because many probes rely on it, changes to quoting or status propagation would have broad impact.
- It intentionally mirrors Autoconf internal behavior; drifting from that pattern could make logs harder to interpret.
- Commands passed into it must already be properly quoted.

## Test/Build Signals
- The visible signal is high-quality `config.log` entries containing command lines and exit statuses.
- Any probe using `AM_RUN_LOG` implicitly tests it when configure is run.
- Failures would usually appear as missing or misleading configure-log diagnostics rather than direct macro errors.
