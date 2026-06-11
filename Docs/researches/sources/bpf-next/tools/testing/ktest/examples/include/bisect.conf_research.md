# Research: sources/bpf-next/tools/testing/ktest/examples/include/bisect.conf

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/ktest/examples/include/bisect.conf`
- Purpose: example `ktest.pl` include for two bisect workflows, ordinary `git bisect` and config-level bisect.
- Important settings: `RUN_TEST := ${SSH} hackbench 50`; `TEST_TYPE = bisect` with `BISECT_GOOD`, `BISECT_BAD`, `CHECKOUT`, `BISECT_TYPE`, `BISECT_CHECK`, `MIN_CONFIG`; alternate `TEST_TYPE = config_bisect` with `CONFIG_BISECT_TYPE`, `CONFIG_BISECT`, `CONFIG_BISECT_GOOD`.
- Dependencies/integration: relies on `defaults.conf` for `SSH`, `THIS_DIR`, and on `ktest.pl` features such as `TEST_START IF`, config-variable `:=`, and bisect-specific options parsed by `%option_map`.
- Risks: examples assume a bootable `config-bisect`, valid git refs, and a remote `hackbench`; config-bisect comments explicitly note a known limitation that “bad” config must be a superset of “good”.
- Study notes: good reference for how the DSL separates temporary config variables (`RUN_TEST :=`) from persistent runtime options (`TEST = ${RUN_TEST}`).
