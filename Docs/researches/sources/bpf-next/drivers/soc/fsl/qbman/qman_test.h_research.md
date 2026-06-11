# Research: sources/bpf-next/drivers/soc/fsl/qbman/qman_test.h

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_test.h`
- Minimal internal test header: exposes the two QMan test entry points and pulls in the private QMan implementation interface.
- Important symbols are just `qman_test_stash()` and `qman_test_api()`.
- Depends on `qman_priv.h`, so tests are intentionally white-box and coupled to internal driver types rather than only public APIs.
- Study note: because this includes the private header, tests can exercise internals but are more brittle against internal refactors.
