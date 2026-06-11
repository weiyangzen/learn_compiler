# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm.c

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm.c`
- Purpose: Linux OS-specific glue for the aic7xxx core; bridges Linux SCSI midlayer, DMA, IRQs, bus reset/error recovery, transport negotiation, module params, and host registration to generic `ahc_*` core logic.
- Important symbols/config: `AIC7XXX_RESET_DELAY`, `aic7xxx_tag_info[]`, global knobs like `aic7xxx_no_reset`, `aic7xxx_extended`, `aic7xxx_pci_parity`, `aic7xxx_allow_memio`, `aic7xxx_seltime`, `aic7xxx_periodic_otag`, module param string `aic7xxx`, and `aic7xxx_driver_template`.
- Dependencies/integration: depends heavily on `aic7xxx_osm.h`, `aic7xxx_inline.h`, Linux SCSI SPI transport APIs, and core functions such as `ahc_reset_channel`, `ahc_fetch_transinfo`, `ahc_queue_scb`, `ahc_intr`, `ahc_init`; `ahc_linux_init()` attaches SPI transport and dispatches PCI/EISA init.
- Notable behavior: `ahc_linux_run_command()` builds HSCBs/SG lists and enforces one-untagged-command rules; `ahc_done()` translates core completion state into Linux completion semantics and adaptive tag-depth feedback; `aic7xxx_setup()` parses legacy boot/module option syntax including brace-delimited `tag_info`.
- Risks/study notes: recovery path is intricate and race-prone (`ahc_linux_queue_recovery_cmd`, queue freeze/unfreeze comments explicitly note races); several stubs/no-ops (`ahc_platform_abort_scbs`, `ahc_platform_flushwork`) mean some semantics likely live elsewhere or are incomplete here; queue-depth control and negotiation updates are central to performance/debugging.
