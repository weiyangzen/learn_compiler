# Research: sources/bpf-next/drivers/net/ethernet/sfc/selftest.h

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/selftest.h`
- Purpose: declares the self-test ABI shared across the driver and ethtool support.
- Important symbols: `struct efx_loopback_self_tests`, `EFX_MAX_PHY_TESTS`, `struct efx_self_tests`, plus prototypes for `efx_selftest()` and async self-test hooks.
- Dependencies: sized by `EFX_MAX_TXQ_PER_CHANNEL`, `EFX_MAX_CHANNELS`, and `LOOPBACK_TEST_MAX`, so it is tightly coupled to queue/channel topology and loopback enum definitions.
- Integration role: result arrays map directly onto ethtool string/data generation in `ethtool_common.c`; value convention is explicit: `1` pass, `-1` fail, `0` not run.
- Risks/study notes: array sizing is part of the ABI between collection and reporting, so any channel/loopback count change must keep these structures in sync.
