# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_hwi.c

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_hwi.c`
Purpose: hardware bring-up, context-memory sizing/extension, PHY/bootstrap setup, SCB/EDB/ESCB allocation, interrupt handling, and low-level queue posting. Important symbols include `asd_init_hw`, `asd_chip_hardrst`, `asd_init_chip`, `asd_init_ctxmem`, `asd_init_scbs`, `asd_init_dl`, `asd_init_escbs`, `asd_hw_isr`, `asd_ascb_alloc_list`, `asd_post_ascb_list`, and `asd_enable_phys`; module params `max_devs` and `max_cmnds` control host-memory extension of DDB/SCB context space. Dependencies span PCI, DMA pools, firmware/sequencer support, dump support, and the hardware register API; integration role is the core adapter runtime used by probe/remove and by higher-level task submission. Major risks: `asd_init_hw()` ignores the return value of `asd_init_ctxmem()`, so DDB bitmap allocation failure can be lost; `asd_propagate_sas_addr()` contradicts its own comment and appears to skip phys with zero addresses instead of populating them; and multi-stage recovery mostly falls back to whole-chip reset, indicating coarse error handling.
