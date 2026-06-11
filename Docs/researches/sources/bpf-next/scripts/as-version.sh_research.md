# Research: sources/bpf-next/scripts/as-version.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/as-version.sh`
- Purpose: probes assembler identity/version and enforces a minimum binutils version unless Clang integrated assembler is explicitly selected.
- Important symbols: `get_canonical_version()` normalizes `x.y.z` into comparable integers; `check_integrated_as()` special-cases `-fintegrated-as`; final logic shells out to `min-tool-version.sh`.
- Dependencies/integration: invoked from build logic to validate toolchain readiness. It runs the compiler driver with `-Wa,--version` against an empty assembler input.
- Risks/study notes: only recognizes GNU assembler output; unknown assemblers hard-fail. Snapshot versions with extra fields are truncated after three components, and distro release suffixes after `-` are stripped.
