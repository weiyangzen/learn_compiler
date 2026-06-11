# Research: sources/bpf-next/tools/testing/ktest/examples/include/min-config.conf

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/ktest/examples/include/min-config.conf`
- Purpose: example definitions for `make_min_config` runs that iteratively shrink a machine’s minimum bootable config.
- Important settings: `TEST_TYPE = make_min_config`; `OUTPUT_MIN_CONFIG`, `IGNORE_CONFIG`, `MIN_CONFIG_TYPE`, `TEST`, `USE_OUTPUT_MIN_CONFIG`; second test reuses the first output as `MIN_CONFIG`.
- Dependencies/integration: relies on `CONFIG_DIR`, `SSH`, `MULTI`, and `ktest.pl`’s `make_min_config` engine that edits `.config`, tests boot/test viability, and persists progress.
- Risks: long-running and stateful by design; the second test is gated on `${MULTI}` and assumes the first output file exists and is boot-valid.
- Study notes: good example of chaining test outputs across `TEST_START` sections without external scripting.
