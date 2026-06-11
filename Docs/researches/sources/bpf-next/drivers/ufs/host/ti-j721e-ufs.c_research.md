# Research: sources/bpf-next/drivers/ufs/host/ti-j721e-ufs.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ti-j721e-ufs.c`
- Purpose: TI J721E glue layer that prepares the Cadence UFS subsystem wrapper and then populates child devices from DT.
- Important symbols: `TI_UFS_SS_CTRL` wrapper register, bits `TI_UFS_SS_RST_N_PCS` and `TI_UFS_SS_CLK_26MHZ`; `ti_j721e_ufs_probe()` determines the MPHY refclk rate and writes wrapper control state.
- Dependencies: platform resource 0 must expose the subsystem control register block; depends on runtime PM, a clock provider, and child DT nodes that likely include the actual Cadence UFS controller.
- Integration role: this is not the UFS host itself; it is a pre-host glue/wrapper driver that releases reset, records wrapper state, and instantiates subordinate devices via `of_platform_populate()`.
- Risks: only exact 26 MHz sets the clock-selection bit; other legal rates are silently accepted without explicit programming. Error paths disable PM, but successful probe leaves child population as the actual integration point.
- Study notes: the resume hook simply replays the cached register value, so persisted wrapper state is the core contract.
