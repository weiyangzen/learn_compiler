# Research: sources/bpf-next/drivers/net/fddi/skfp/drvfbi.c

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/drvfbi.c`
- Purpose/integration: board-dependent control for FBI/SysKonnect hardware: reset/start/stop, watchdog, LED policy, address readout, DAS bypass control, and top-level IRQ entrypoints for MAC/PLC/timer.
- Important symbols/deps: `card_start()` and `card_stop()` sequence PCI/HPI/reset registers in `skfbi.h`; `mac1_irq()` handles FORMAC TX abort/lock/underrun/parity status and restarts TX through `formac_tx_restart()`/`llc_restart_tx()`; `read_address()` reads board MAC and connector/PMD info using `bitrev8`; `init_board()` determines SAS vs DAS and bypass presence from `B0_DAS`.
- Risks/study notes: register programming is highly order-sensitive and guarded by `#ifdef PCI`; address handling mixes physical/home/canonical byte order, so callers must know which representation they want; LED indication depends on PCM state `PC8_ACTIVE` and `rmt_indication()` ring-up semantics.
