# Research: sources/coccinelle/demos/itimer.c

## Purpose
A realistic kernel-derived sample centered on `do_setitimer`. It gives semantic patches a nontrivial switch statement, repeated normalization logic, and assignments into the current task structure.

## Important APIs/Data Structures
- Concrete call/definition surface includes `do_setitimer`, `do_getitimer`, `timeval_to_cputime`, `cputime_eq`, `jiffies_to_cputime`.
- Named record types appearing in the file include `itimerval`.

## Control Flow
The function first optionally snapshots the old timer via `do_getitimer`, then switches on `which`. Both `ITIMER_VIRTUAL` and `ITIMER_PROF` cases normalize zero-valued expiration to one jiffy, store value and interval fields, and break; the default case returns `-EINVAL`.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `do_setitimer`, `do_getitimer`, `timeval_to_cputime`, `cputime_eq`, `jiffies_to_cputime`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
