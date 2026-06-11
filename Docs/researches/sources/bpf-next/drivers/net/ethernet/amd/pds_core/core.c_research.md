# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/core.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/core.c`
Central queue/interrupt/lifecycle engine: it owns the notifier chain, MSI-X allocation/free, QCQ allocation/free, core device init (`pdsc_core_init`), setup/teardown/start/stop, and firmware health transitions (`pdsc_fw_down`, `pdsc_fw_up`, `pdsc_health_thread`). Important symbols are `pdsc_qcq_alloc`, `pdsc_intr_alloc`, `pdsc_setup`, `pdsc_teardown`, `pdsc_adminq_wait_and_dec_once_unused`, and `pdsc_viftype_defaults`; dependencies include `debugfs`, `adminq`, device-command helpers, devlink health, and workqueues. Risks/study notes: teardown waits for AdminQ quiescence with a busy-spin loop; recovery correctness depends on `PDSC_S_FW_DEAD` blocking new AdminQ users; QCQ interrupt allocation is hardwired to `pdsc_adminq_isr`, so interrupt-backed QCQs are currently specialized rather than generic.
