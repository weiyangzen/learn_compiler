# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_live_stack.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_live_stack.c`
Very broad verifier liveness and stack-use/def regression suite spanning direct stack reads/writes, subprog argument tracking, callbacks, tail calls, iterator kfuncs, per-4-byte slot liveness, ancestor-frame propagation, and several known unsound-pruning reproducers. Key symbols are `map`, `array_map_8b`, `map_array`, many `__msg`-anchored logging tests, and a large set of helper/subprog callbacks used to force specific live-stack shapes across frames and checkpoints. Integration role is deep verifier implementation coverage for static liveness and cleanup; study it as a catalog of historical bugs where dead/live misclassification turns into type confusion, missed nullability, or loss of stack-derived pointer provenance.
