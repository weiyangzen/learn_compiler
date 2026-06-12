# Research: sources/bcc/libbpf-tools/sigsnoop_example.txt

## Purpose
Demonstration and usage text for the sigsnoop tool, showing typical output and command-line help.

## Important APIs/Data Structures
No code APIs. Documents visible fields: time, PID, command, signal, target PID, and result. The sample corresponds to `struct event` fields, though the shown header omits the `TCOMM` column present in current userspace code.

## Control Flow
Describes a sample run of `./sigsnoop -n`, followed by help output for options such as `-k`, `-n`, `-p`, `-s`, and `-x`.

## Dependencies
Depends conceptually on the built `sigsnoop` binary and its argp help output.

## Integration Points
Acts as user-facing documentation for `sigsnoop.c` and `sigsnoop.bpf.c`.

## Risks
The example help text appears stale relative to the current code: current usage supports comma-separated signals and prints `TCOMM`, while the example describes a singular signal and lacks that column.

## Test/Build Signals
A documentation check can compare this file against `./sigsnoop -h` and sample output headers from the current binary.
