# Research: sources/elfutils/tests/run-funcretval-struct.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-funcretval-struct.sh`
- Purpose/integration: exact-output ABI regression for struct return-value locations on a RISC-V test binary. It checks symbolic return-location tuples for `main`, `dmkpt`, `mkpt`, `ldiv`, and `div`, so this is the precise semantic counterpart to the native smoke test.
- Risks/study notes: architecture-specific and tightly coupled to prerecorded DWARF plus calling convention expectations. High-value if the return-value location printer or ABI logic changes.
