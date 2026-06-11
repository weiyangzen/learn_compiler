# Research: sources/bpf-next/drivers/scsi/pmcraid.c

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/pmcraid.c`
- Purpose: full PCI/SCSI low-level driver for PMC Sierra MaxRAID adapters; owns probe/remove, DMA buffer setup, command submission/completion, reset/recovery, resource discovery, AEN delivery, and management interfaces.
- Important symbols/config: module params `log_level`, `debug`, `disable_aen`, `pmcraid_enable_msix`; `pmcraid_host_template`; `pmcraid_pci_table`; command-pool helpers (`pmcraid_get_free_cmd`, `_pmcraid_fire_command`); reset FSM in `pmcraid_ioa_reset`; HCAM/AEN paths (`pmcraid_send_hcam`, `pmcraid_process_ccn`, `pmcraid_process_ldn`); generic-netlink family `pmcraid_event_family`; char device/ioctl path.
- Dependencies: Linux PCI, DMA pools, SCSI midlayer, generic netlink, tasklets/workqueues/timers, plus hardware layout/macros from `pmcraid.h`. Firmware-facing behavior is driven by MMIO doorbells/registers and packed DMA control blocks.
- Integration role: bridges controller firmware resources into Linux SCSI devices, exposes controller state/events to user space, and coordinates asynchronous firmware notifications with deferred host add/remove via `worker_q`.
- Risks: concurrency is dense and cross-context (ISR, tasklet, timer, workqueue, EH thread, ioctl); reset sequencing is easy to break. Source-visible issues include unchecked `pmcraid_send_hcam()` use after `pmcraid_init_hcam()` can return `NULL`, `pmcraid_process_ldn()` tests `ccn.ignore` instead of `ldn.ignore`, and `pmcraid_remove()` never decrements `pmcraid_adapter_count`.
- Study notes: trace the lifecycle `probe -> reset_bringup -> identify_hrrq -> get_fwversion -> querycfg -> init_res_table -> set_timestamp -> set_supported_devs`; then separately trace normal I/O (`queuecommand -> build_ioadl -> tasklet -> pmcraid_io_done`) and reset/error recovery.
