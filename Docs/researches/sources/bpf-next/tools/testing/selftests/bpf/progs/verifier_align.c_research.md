# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_align.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_align.c`
Purpose: verifier range/alignment regression suite, mostly raw-assembly programs with expected state logs. Important symbols: naked tests like `mov`, `shift`, `unknown_shift`, `packet_variable_offset`, `dubious_pointer_arithmetic`, using helper macros to load packet pointers and unknown scalars. Dependencies/integration: TC section plus many `__msg` expectations from `bpf_misc.h`. Risks/study: this file is about verifier math state, especially `var_off`, fixed offsets, and packet-pointer alignment after scalar arithmetic.
