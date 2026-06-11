# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_gnss.h

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_gnss.h`
- Purpose: GNSS constants, local worker state, and config-dependent function declarations.
- Important symbols: bus/protocol constants such as `ICE_E810T_GNSS_I2C_BUS`, `ICE_GNSS_UBX_I2C_BUS_ADDR`, write/read sizing macros, and `struct gnss_serial` holding the PF back-pointer plus delayed worker.
- Configuration: feature is compiled behind `CONFIG_GNSS`; otherwise inline stubs make calls no-ops and module presence always false.
- Integration role: shared contract for GNSS code and the rest of the driver.
- Risks/study notes: timing behavior is encoded here (`20 ms` poll delay, `100 ms` post-message delay), so tuning or regressions will usually start from this header.
