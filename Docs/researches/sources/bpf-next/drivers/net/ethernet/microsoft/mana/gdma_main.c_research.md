# Research: sources/bpf-next/drivers/net/ethernet/microsoft/mana/gdma_main.c

Source group: `group-002597-328aa1e361e3`
Grouped report: `Docs/researches/groups/group-002597-328aa1e361e3_research.md`

## `sources/bpf-next/drivers/net/ethernet/microsoft/mana/gdma_main.c`

- Purpose: main GDMA/MANA PCI driver implementation. It probes the device, maps BAR0, initializes register windows, sets up IRQs/workqueues/HWC, manages GDMA queues and DMA regions, handles service/recovery events, and exposes shared GDMA helper APIs.
- Important symbols: `mana_gd_probe/remove/suspend/resume/shutdown`; register init helpers `mana_gd_init_pf_regs`/`_vf_regs`; request path `mana_gd_send_request`; queue lifecycle (`mana_gd_create_*`, `mana_gd_destroy_queue`, `mana_gd_post_work_request`, `mana_gd_poll_cq`); IRQ setup (`mana_gd_setup_irqs`, `mana_gd_setup_dyn_irqs`); EQ processing (`mana_gd_process_eqe`, `mana_gd_process_eq_events`); recovery/service plumbing (`mana_schedule_serv_work`, delayed `mana_dev_recovery_work`).
- Dependencies: heavy PCI/MSI/DMA kernel infrastructure, debugfs, workqueues, NUMA/CPU topology APIs, and MANA/HWC interfaces from `net/mana/*`. It also calls into other subsystems not shown here: `mana_probe`, `mana_rdma_probe`, `mana_hwc_create_channel`, `mana_smc_*`.
- Integration role: central transport/ownership layer for the whole driver. Other MANA pieces rely on `gdma_context`, queue allocation/posting, completion polling, request/response transport, and PCI lifecycle managed here.
- Risks: this file is hardware-ABI sensitive. Register offsets, queue formats, and doorbell math must match device spec exactly. It also has many failure-unwind paths and asynchronous recovery paths, so lifetime bugs are plausible. Notable robustness work visible here includes BAR bounds validation, doorbell page size checks, DMA-region sizing checks, and recovery fallback on `-ETIMEDOUT`/`-EPROTO`.
- Study notes: follow execution in this order: `mana_gd_probe` -> `mana_gd_setup` -> register/HWC/IRQ/resource queries -> `mana_probe`/`mana_rdma_probe`. For datapath mechanics, focus on `mana_gd_ring_doorbell`, `mana_gd_post_work_request`, and `mana_gd_poll_cq`. For recovery, trace `GDMA_EQE_HWC_*` handling into `mana_schedule_serv_work` and the delayed recovery list.
