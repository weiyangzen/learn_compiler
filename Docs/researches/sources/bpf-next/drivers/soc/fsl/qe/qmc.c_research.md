# Research: sources/bpf-next/drivers/soc/fsl/qe/qmc.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/qmc.c`
- Purpose: main CPM1/QE QMC platform driver plus exported per-channel API for timeslot assignment, parameter programming, DMA BD submission/completion, start/stop/reset, and DT/phandle lookup.
- Important symbols/config: dense register/bitfield map for SCC/UCC/QMC PRAM; `struct qmc`, `struct qmc_chan`, `struct qmc_data`; descriptor rings fixed at `QMC_NB_TXBDS`/`QMC_NB_RXBDS` = 8; mode split between `QMC_HDLC` and `QMC_TRANSPARENT`; version split via `qmc_is_qe()` and `qmc_data_{cpm1,qe}`.
- Dependencies/integration: depends on TSA (`tsa_serial_*`) for slot topology and serial connection, CPM/QE command paths (`cpm_command`, `qe_issue_cmd`), DMA-coherent BD/interrupt tables, and DT child nodes describing channel ids and masks. Probe allocates PRAM/DPRAM resources, initializes TSA tables, SCC/UCC state, interrupt rings, then populates child devices.
- Risks/study notes: locking is split across `ts_lock`, `tx_lock`, `rx_lock`; API correctness depends on callers stopping directions before changing TS masks. `qmc_chan_stop/start()` take `ts_lock` and call helpers that take tx/rx locks, so lock ordering matters. `qmc_chan_put()` uses `put_device(chan->qmc->dev)`, but the getters shown do not obviously increment a refcount before returning, so lifetime handling deserves a closer audit. Error cleanup in probe/remove uses `qmc_setbits32(..., 0)` where a clear helper would read more naturally.
