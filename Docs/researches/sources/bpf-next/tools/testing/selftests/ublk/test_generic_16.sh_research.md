# Research: sources/bpf-next/tools/testing/selftests/ublk/test_generic_16.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_16.sh`
Purpose: tests safe-stop semantics, expecting success on idle devices and failure on devices with active openers. Important symbols: `_have_feature "SAFE_STOP_DEV"`, `${UBLK_PROG} stop --safe`, and a background `dd` to keep the device busy. Integration role: validates `UBLK_U_CMD_TRY_STOP_DEV` behavior exposed by the CLI. Risk: opener timing is based on a short sleep and could be sensitive on slow systems.
