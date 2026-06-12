# Research: sources/distcc/contrib/distccd-on-servers

## Purpose
`distccd-on-servers` is an admin helper for deploying and controlling distccd across a fleet of remote servers over SSH for testing or ad hoc setups.

## Important APIs/Data Structures
- Required environment variables: `DISTCC_LOC`, `DISTCCD_MACHINES`, `DISTCCD_REMOTE_LOC`, `DISTCCD_ARGS`, and `DISTCCD_TMPDIR`.
- Shell functions: `Usage`, `Doing`, `Install`, `Start`, `Psing`, `Status`, and `Stop`.
- A `case` dispatch at the bottom maps `start|stop|restart|install|status|ps` commands.

## Control Flow
The script first enforces required environment variables and uses an EXIT trap to print usage if initialization fails. `Install` copies the local distcc tree to each remote server. `Start` runs remote `distccd` with the provided args and `TMPDIR`. `Status` and `Psing` inspect remote processes via `ssh`. `Stop` repeatedly finds and kills matching distcc processes on each server. The command-line `case` chooses the function to run.

## Dependencies
- Bash, `ssh`, `scp`, remote `ps`, `grep`, and `kill`.
- A reachable list of remote servers and permission to create/remove directories there.

## Integration Points
- Supports manual distributed test infrastructure rather than the normal build.
- Coordinates closely with pump/distccd deployment paths and remote temp-directory behavior.

## Risks
- Remote process matching is grep-based and can kill unintended processes if paths overlap.
- Error aggregation is weak: only the last failing server is retained.
- Requires broad SSH access and performs recursive remote deletes.

## Test/Build Signals
Operational signals are successful remote install/start/status/stop behavior and visible distccd processes on the target servers. No automated tests are embedded.
