## `sources/bpf-next/drivers/scsi/lpfc/lpfc_init.c`

This chunk covers much of the LPFC driver initialization, teardown, PCI/PM/error-recovery integration, SLI-3 vs SLI-4 dispatch, queue/interrupt setup, firmware update handling, congestion-buffer registration, CPU hotplug handling, and module registration.

Important symbols and flows:
- HBA lifetime: `lpfc_hba_alloc`, `lpfc_hba_free`, `lpfc_create_shost`, `lpfc_destroy_shost`, `lpfc_post_init_setup`.
- PCI probe/remove split:
  - `lpfc_pci_probe_one` reads `LPFC_SLI_INTF` and dispatches to `lpfc_pci_probe_one_s3` or `lpfc_pci_probe_one_s4`.
  - `lpfc_pci_remove_one` dispatches by `phba->pci_dev_grp`.
- PCI memory mapping:
  - SLI-3: `lpfc_sli_pci_mem_setup/unset` maps BAR0 SLIM and BAR2 control registers, allocates coherent SLIM/HBQ DMA areas.
  - SLI-4: `lpfc_sli4_pci_mem_setup/unset` maps BARs differently by interface type `0`, `2`, or `6`, then installs doorbell/EQ/CQ function pointers.
- SLI-4 queue lifecycle:
  - Allocation: `lpfc_sli4_queue_create`, `lpfc_alloc_io_wq_cq`.
  - Firmware setup: `lpfc_sli4_queue_setup`, `lpfc_create_wq_cq`, `lpfc_setup_cq_lookup`.
  - Teardown: `lpfc_sli4_queue_unset`, `lpfc_sli4_queue_destroy`, release helpers.
- Interrupt handling:
  - SLI-3 supports MSI-X, MSI, INTx via `lpfc_sli_enable_intr`.
  - SLI-4 supports MSI-X, MSI, INTx via `lpfc_sli4_enable_intr`, with CPU/vector mapping and affinity management.
- CPU affinity/hotplug:
  - `lpfc_cpu_map_array_init`, `lpfc_hba_eq_hdl_array_init`, `lpfc_cpu_affinity_check`.
  - `lpfc_cpu_offline` starts EQ polling for vectors losing their CPU; `lpfc_cpu_online` stops polling when CPU returns.
  - `lpfc_irq_rebalance` migrates affinity in NUMA/non-hyperthread modes.
- SLI-4 capability/config discovery:
  - `lpfc_sli4_post_status_check`
  - `lpfc_sli4_read_config`
  - `lpfc_get_sli4_parameters`
  - `lpfc_map_topology`
- Firmware update path:
  - `lpfc_sli4_request_firmware_update`
  - `lpfc_write_firmware`
  - `lpfc_log_write_firmware_error`
  - Parses `.grp` firmware header fields, checks magic numbers by ASIC family, writes firmware through DMA buffers and `lpfc_wr_object`.
- Congestion management:
  - `lpfc_cgn_calc_crc32`
  - `lpfc_init_congestion_buf`
  - `lpfc_init_congestion_stat`
  - `lpfc_reg_congestion_buf`, `lpfc_unreg_congestion_buf`.
- Module registration:
  - `lpfc_driver` is the PCI driver with probe/remove/shutdown/PM/error handlers.
  - `lpfc_init` registers misc device `lpfcmgmt`, FC transport templates, CPU hotplug state, and PCI driver.
  - `lpfc_exit` unregisters these resources.

Dependencies and integration:
- Linux kernel PCI, DMA, IRQ, CPU hotplug, SCSI FC transport, firmware loader, miscdevice, timers, kthreads, mempool, spinlocks, cpumasks, RCU, and list APIs.
- Heavily depends on LPFC-local mailbox helpers, queue helpers, logging helpers, bitfield macros, NVMe/NVMET integration, RAS logging, debugfs, and SCSI/NVMe transport glue.
- ABI/binary-tooling-relevant points include PCI config register `LPFC_SLI_INTF`, BAR offsets, coherent DMA layout/alignment, firmware `.grp` header parsing, endian setup mailbox data, and SLI-4 bootstrap mailbox physical-address encoding.

Risks and edge cases visible:
- Several teardown paths require strict ordering: interrupts, queues, worker thread, DMA buffers, PCI mappings, and transport objects are interdependent.
- `lpfc_sli4_xri_exchange_busy_wait` can wait indefinitely after timeout, logging every long interval until XRI busy lists drain.
- Queue destroy waits on `LPFC_QUEUE_FREE_WAIT`; incorrect producer clearing could stall unload.
- SLI-4 BAR mapping differs sharply by `if_type`; wrong capability interpretation can leave register pointers unset or invalid.
- Firmware update copies fixed-size pages from firmware data and relies on mailbox/object-write status and header fields; bad firmware family/magic is rejected.
- CPU affinity code assumes usable CPU maps and IRQ vector assignments; fallback paths exist for unassigned CPUs, but mapping correctness is central to queue setup.

Study notes:
- Treat this file as the orchestration layer for LPFC device bring-up and shutdown.
- Follow SLI-4 initialization in this order: PCI enable → API table → BAR mapping → driver resources → interrupt enable → CPU affinity → SCSI host → SLI4 HBA setup → post-init.
- For teardown, study the reverse order and note where transport cleanup happens before hardware reset.
- Queue setup is two-phase: allocate host-side queue objects first, then issue firmware create commands.
- Interrupt mode fallback is deliberate: MSI-X first, then MSI, then INTx.
- SLI-3 and SLI-4 share top-level PCI/PM/error handler entry points but diverge into separate implementation paths almost immediately.
