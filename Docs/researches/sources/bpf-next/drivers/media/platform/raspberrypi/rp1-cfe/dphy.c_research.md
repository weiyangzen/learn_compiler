# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/dphy.c

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/dphy.c`
- Purpose: low-level control for the Synopsys D-PHY host block used by RP1 CSI-2.
- Important symbols: test-interface helpers (`set_tstclk`, `set_testen`, `set_testdin`, `dphy_transaction()`), `dphy_set_hsfreqrange()`, `dphy_init()`, `dphy_start()`, `dphy_stop()`, and `dphy_probe()`.
- Dependencies: raw MMIO plus caller-managed PM/clock context.
- Integration role: `csi2_open_rx()` and `csi2_close_rx()` delegate PHY bring-up/teardown here.
- Risks/study notes: HS frequency selection is table-driven for 80..1500 Mbps; out-of-range rates only log an error and still choose the nearest entry. The test-interface write sequence is hardware-specific and worth treating as programming protocol, not generic register poking.
