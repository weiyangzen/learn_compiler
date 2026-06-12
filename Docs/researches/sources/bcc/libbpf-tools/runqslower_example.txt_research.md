# Research: sources/bcc/libbpf-tools/runqslower_example.txt

## Purpose

This text file documents sample usage and expected output for the Linux BPF CO-RE `runqslower` tool. It explains that the tool reports high scheduler run queue latency: tasks that were ready to run but waited on CPU availability longer than the threshold.

## Important APIs/data structures

- The documented command is `runqslower`.
- The default threshold shown is `10000 us`.
- Output columns in the sample are `TIME`, `COMM`, `TID`, and `LAT(us)`.
- The usage section documents `-p/--pid`, `-t/--tid`, `-v/--verbose`, help, usage, and version options.
- The prose references `perf sched` as a deeper follow-up analysis tool.

## Control flow

The file is documentation rather than executable code. It starts with a short description, shows a default invocation, presents sample output from a Linux kernel build workload, explains the meaning of the output and default threshold, links to related scheduling analysis material, and includes a help/usage transcript.

## Dependencies

The example depends conceptually on the compiled `runqslower` binary and the scheduler/BPF functionality implemented by `runqslower.c`, `runqslower.bpf.c`, and `runqslower.h`. It also references external `perf sched` analysis as a complementary workflow, but the file itself has no build-time dependencies.

## Integration points

This file is user-facing documentation for the runqslower tool in the same directory. It should stay aligned with `runqslower.c` option parsing and output formatting. The current code supports additional documented-in-code options such as `-c COMM` and `-P`, so this example is a compatibility signal that may need updating when CLI help changes.

## Risks

- The embedded usage text appears older than the current `runqslower.c` help because it does not mention `-c COMM` or `-P` previous-task output.
- The bug-report address differs from the source files' `argp_program_bug_address`, which points at the BCC libbpf-tools GitHub path.
- Sample output from a kernel build is illustrative, not a stable test oracle.
- The default threshold punctuation in prose includes a period after `10000 us`, while the current code prints without that punctuation.

## Test/build signals

This file is not compiled. Useful validation is documentation drift checking against `runqslower --help` and a smoke run showing the default banner and columns. A stronger documentation test would compare the listed options and output columns with `runqslower.c`'s `argp_program_doc`, `opts`, and header-printing logic.
