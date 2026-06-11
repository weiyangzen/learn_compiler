# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/za-fork-asm.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/za-fork-asm.S`
- Purpose: assembly portion of ZA fork inheritance test; initializes ZA with a sentinel and verifies ZA/SVCR state after fork.
- Important symbols: `fork_test`, `verify_fork`, `MAGIC`, `scratch`, calls into `fork_test_c`.
- Dependencies: `sme-inst.h` for `smstart_za`, `_ldr_za`, `_str_za`.
- Integration role: guarantees direct architectural ZA manipulation without compiler interference; C side handles process control.
- Risks/study notes: only checks one word of one ZA vector, so this is a targeted inheritance smoke test, not a full matrix/state integrity test.
