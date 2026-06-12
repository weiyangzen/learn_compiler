# Research: sources/gcc/gcc/dbgcnt.def

## Purpose
`dbgcnt.def` is the declarative source of truth for GCC debug counters. It documents the intended usage model and supplies the alphabetized list of counter names that other compilation units expand through the `DEBUG_COUNTER` macro.

## Important APIs/data structures
- The file's effective data structure is the ordered sequence of `DEBUG_COUNTER(name)` entries.
- It is consumed in at least two ways:
  - `dbgcnt.h` expands it into `enum debug_counter`.
  - `dbgcnt.cc` expands it into the `string2counter_map map[]` table.
- The long comment block is operational documentation for `dbg_cnt`, `-fdbg-cnt=`, and a shell-script-based binary search workflow.

## Control flow
There is no executable logic in the file, but it drives generation flow elsewhere. Including translation units define `DEBUG_COUNTER` differently, include `dbgcnt.def`, and thereby synthesize either enum members or `(name, enum)` mapping rows. The order matters: `dbgcnt.cc` selftests expect the list to remain alphabetically sorted, and command-line lookup linearly searches the generated mapping by name.

## Dependencies
- Depends on includers to define `DEBUG_COUNTER` before inclusion and `#undef` it afterward.
- Conceptually tied to `dbgcnt.h` and `dbgcnt.cc`, which provide the runtime behavior.

## Integration points
- Every pass that wants a new debug gate adds a symbol here, then uses `dbg_cnt(counter_name)` in implementation code.
- Command-line debug gating exposes these names through `-fdbg-cnt=<counter>:...`.
- Pass dumps and failure triage workflows rely on this registry being stable and descriptive.

## Risks
- The list must stay sorted alphabetically; otherwise selftests fail and name lookup assumptions become less predictable.
- Renaming or deleting entries changes the public option surface for compiler debugging.
- Adding coarse-grained counters can make bisection less useful; the comment guidance pushes authors toward fine-grained transformation sites.

## Test/build signals
- `dbgcnt.cc` contains a selftest that validates lexical ordering of adjacent names.
- The extensive header comment is itself a maintenance signal: this file doubles as the user/developer contract for debug-counter semantics.
