# Research: sources/bpf-next/drivers/soc/fsl/qbman/bman_test.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_test.c`
- Purpose: simple module wrapper that runs BMan self-tests at module init when enabled.
- Important symbols: `test_init()` conditionally calls `bman_test_api()` under `CONFIG_FSL_BMAN_TEST_API`.
- Dependencies/integration: depends on test implementation in `bman_test_api.c`.
- Risks: no runtime gating beyond Kconfig; init-time failures only surface through warnings/logs in the test body.
