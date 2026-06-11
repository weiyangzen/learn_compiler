# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_phc.c

Source group: `group-002611-8c6b32fd7e3e`
Grouped report: `Docs/researches/groups/group-002611-8c6b32fd7e3e_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_phc.c`
- Purpose: PTP/PHC and hardware timestamping support. It maps Linux hwtstamp/PTP APIs onto Ionic firmware queue/filter controls and onto the device hardware timestamp counter.
- Important symbols/configuration: filter/mode translators `ionic_hwstamp_tx_mode` and `ionic_hwstamp_rx_filt`; config orchestrator `ionic_lif_hwstamp_set_ts_config`; replay/recreate helpers for post-reset recovery; raw counter read path `ionic_hwstamp_read`; PHC callbacks `ionic_phc_adjfine`, `ionic_phc_adjtime`, `ionic_phc_settime64`, `ionic_phc_gettimex64`, `ionic_phc_aux_work`; allocator/registration helpers `ionic_lif_alloc_phc`, `ionic_lif_register_phc`, `ionic_lif_unregister_phc`.
- Dependencies/integration role: depends on PHC capability bits and timestamp conversion parameters advertised in device/LIF identity, plus special Tx/Rx timestamp queues and RX steering filters managed in `ionic_lif.c`. Uses Linux `cyclecounter`/`timecounter`/PTP core to expose the NIC clock.
- Risks: timestamp mode changes are multi-step and partially reversible; the error labels in `ionic_lif_hwstamp_set_ts_config` show rollback paths, but queues may remain allocated even on failure. Accurate timekeeping depends on correct `hwstamp_mask`, `mult`, and `shift` values from firmware. The code intentionally stops PHC adjustments during firmware reset, so time continuity across upgrades is not guaranteed.
- Study notes: there are two related but distinct features here: packet timestamp enablement via queues/filters, and PHC clock maintenance via `timecounter`. Recovery logic matters because hwstamp state must be replayed after FW reset and special queues may need recreation after netdev reopen.
