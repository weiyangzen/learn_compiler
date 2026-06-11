# Research: sources/bpf-next/tools/testing/selftests/powerpc/switch_endian/check.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/switch_endian/check.S`
Purpose: reverse-endian/natively included check routine that validates preserved register state around `switch_endian`. It checks many GPRs, CR bits, and LR against a pattern in `r15`, exits with failing register marker in `r3` on mismatch, then invokes the syscall via `nop` slot at the end. Dependencies: `common.h` syscall numbers and direct startup conventions. Integration role: reusable register-consistency checker included in the final test in both endian encodings. Risks/study notes: the leading `nop` is intentionally illegal in reverse-endian mode, which is a core part of the validation scheme.
