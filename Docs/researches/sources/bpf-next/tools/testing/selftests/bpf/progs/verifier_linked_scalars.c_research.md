# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_linked_scalars.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_linked_scalars.c`
Large regression file for linked-scalar IDs, constant-offset propagation, `sync_linked_regs()`, `regsafe()` pruning, and ALU32/ALU64 interaction. Important symbols are the many small naked tests around add/sub with positive or negative immediates, self-add, stale deltas, `BPF_ADD_CONST32` vs `BPF_ADD_CONST64`, iterator-triggered precision propagation, and stack writes used to turn bad deductions into concrete verifier failures. Integration role is verifier abstract-interpretation coverage; the main risk is unsound state pruning or wrong delta propagation silently converting unreachable `div by zero` checks into reachable ones.
