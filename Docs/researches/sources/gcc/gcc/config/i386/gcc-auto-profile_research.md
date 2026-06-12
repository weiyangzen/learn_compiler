# Research: sources/gcc/gcc/config/i386/gcc-auto-profile

## Purpose
This shell script automates collection of AutoFDO branch profiles for GCC using Linux `perf`. It chooses an event specification appropriate for the current Intel or AMD CPU and then records branch stacks into `perf.data`.

## Important APIs/data structures
- Positional CLI handling for `--kernel`, `--all`, `-a`, `-p`, and the profiled command.
- Variables `FLAGS`, `vendor`, and `E` (the selected perf event string).
- External tools/files: `/proc/cpuinfo`, `perf list`, `perf record`, `sed`.

## Control flow
1. Parse high-level flags and derive the user/kernel profiling suffix in `FLAGS`.
2. Detect CPU vendor from `/proc/cpuinfo`; reject unsupported vendors and AMD CPUs lacking `brs`/`amd_lbr_v2`.
3. Warn if running under a hypervisor.
4. For Intel family 6 CPUs, match the first reported model against a long `case` table and assign a hardware event selector.
5. If the CPU model is unknown, probe generic event names through `perf list`; otherwise error out with an update hint.
6. Run `perf record --inherit -o perf.data -e $E -b "$@"`.
7. If the first run fails, strip `/p` or `:p` precision qualifiers and retry.

## Dependencies
- Requires a Linux environment with `/proc/cpuinfo`.
- Depends on `perf` supporting branch-stack recording and the chosen events.
- Generated from `contrib/gen_autofdo_event.py`.

## Integration points
- Intended for developers generating profiles consumed by GCC's AutoFDO workflow.
- Encodes CPU knowledge that must stay in sync with `gen_autofdo_event.py` and new microarchitectures.

## Risks
- The event table can age quickly as new CPU models appear.
- Quoting/command handling is shell-based; subtle script bugs would affect profiling reproducibility.
- VM environments may appear to work while silently producing poor branch data.

## Test/build signals
- There is no compile phase; the main signal is successful `perf record` execution and creation of usable `perf.data`.
- Practical regression checks are on supported Intel/AMD machines plus validation that the fallback retry path still works.
