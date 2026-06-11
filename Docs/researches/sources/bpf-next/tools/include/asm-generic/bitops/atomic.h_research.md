# Research: sources/bpf-next/tools/include/asm-generic/bitops/atomic.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitops/atomic.h`
- Aliases `set_bit` and `clear_bit` to the test-and-set/test-and-clear versions. This is the generic atomic bitops exposure layer.
- Dependency: requires low-level `test_and_set_bit()` and `test_and_clear_bit()` from the selected atomic implementation.
- Study note: the comment makes clear this favors simplicity over x86-style constant optimization tricks.
