# Research: sources/bpf-next/drivers/nvme/host/pci.c

Source group: `group-002934-527e96c243ac`
Grouped report: `Docs/researches/groups/group-002934-527e96c243ac_research.md`

## `sources/bpf-next/drivers/nvme/host/pci.c`
- Purpose: primary NVMe PCIe host transport; owns PCI probe/remove, admin/I/O queue creation, request submission/completion, reset/error recovery, power management, and transport-specific sysfs exposure.
- Important symbols/configuration: `struct nvme_dev`, `struct nvme_queue`, `struct nvme_iod` are the core state carriers; module params tune interrupt threading, CMB SQE usage, HMB size, SGL threshold, queue depth/counts, ACPI quirks, and runtime quirk overrides via `quirks=VID:DID:quirk_names`.
- Request/data path: `nvme_queue_rq`/`nvme_queue_rqs` call `nvme_prep_rq`, which builds commands and maps payloads via PRPs or SGLs (`nvme_map_data`, `nvme_map_metadata`), then copies SQEs into DMA-backed submission queues and rings doorbells; completions flow through `nvme_irq`/`nvme_poll`, `nvme_handle_cqe`, and `nvme_pci_complete_rq`.
- Queue/interrupt setup: admin queue is configured in `nvme_pci_configure_admin_queue`; I/O queues are sized and mapped in `nvme_setup_io_queues`, `nvme_setup_irqs`, and `nvme_create_io_queues`; blk-mq integration is through `nvme_mq_admin_ops`, `nvme_mq_ops`, tagsets, and queue-to-IRQ mapping.
- Memory/features: supports doorbell buffer memory (`nvme_dbbuf_*`), controller memory buffer SQ storage (`nvme_map_cmb`, `nvme_alloc_sq_cmds`), and host memory buffer allocation/programming (`nvme_setup_host_mem`, `nvme_set_host_mem`); these are transport-visible performance features with substantial lifetime management.
- Dependencies/integration role: tightly coupled to Linux PCI, DMA, blk-mq, integrity, p2pdma, DMI/ACPI, PM, and NVMe core helpers from `nvme.h`; exported behavior is wrapped by `nvme_pci_ctrl_ops` and registered via `pci_driver nvme_driver`.
- Risks: heavy concurrency around `shutdown_lock`, queue flag bits, timeout/reset races, and IRQ teardown; DMA unmap correctness depends on flags like `IOD_SINGLE_SEGMENT`/`IOD_ABORTED`; dynamic quirk parsing mutates controller behavior at load time; many fallback paths intentionally keep admin-only functionality alive, so partial initialization states matter.
- Study notes: read in three passes: `nvme_probe`/`nvme_reset_work` for lifecycle, `nvme_prep_rq` plus PRP/SGL helpers for I/O mapping, and `nvme_timeout`/`nvme_dev_disable` for failure handling; `BUILD_BUG_ON` and `static_assert` calls encode ABI/layout assumptions for command structures and descriptor sizing.
