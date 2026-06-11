# Research: sources/bpf-next/drivers/nvme/target/pci-epf.c

Source group: `group-002937-f11b9e3bde35`
Grouped report: `Docs/researches/groups/group-002937-f11b9e3bde35_research.md`

## `sources/bpf-next/drivers/nvme/target/pci-epf.c`
- Purpose: implements an NVMe target transport over PCI endpoint function hardware, exposing the target as an NVMe PCI controller instead of a fabrics transport.
- Important symbols/configuration: `struct nvmet_pci_epf_ctrl` owns BAR state, queue arrays, IRQ state, controller polling, and target controller linkage; `struct nvmet_pci_epf_queue` models both SQs and CQs; `nvmet_pci_epf_fabrics_ops` fills PCI-specific transport callbacks including queue create/delete and feature get/set; configfs attributes `portid`, `subsysnqn`, `mdts_kb` configure which target port/subsystem is exposed and the advertised MDTS; BAR sizing and IRQ mode are negotiated via EPC features.
- Dependencies: PCI endpoint framework (`pci_epf`, `pci_epc`), DMAengine/MMIO mapping, NVMe register layout, target core queue/controller helpers from `nvmet.h`, and configfs for endpoint-function configuration.
- Integration role: registers both a PCI EPF driver and an `nvmet` transport of type `NVMF_TRTYPE_PCI`. It bridges host-visible NVMe PCI doorbells/queues to `nvmet_req` execution and completion posting.
- Risks: queue processing is highly stateful and polling-driven. PRP/SGL parsing, CQ fullness checks, IRQ coalescing, partial EPC mappings, and link up/down transitions are all potential failure points. Data transfer falls back from DMA to MMIO, which is simpler but potentially expensive. PI is explicitly rejected during controller creation.
- Study notes: follow `nvmet_pci_epf_epc_init` -> `nvmet_pci_epf_create_ctrl` -> `nvmet_pci_epf_init_bar`; runtime request flow is `poll_sqs` -> `process_sq` -> `alloc_iod` -> `nvmet_req_init/execute` -> `cq_work`. The file also reuses feature structs declared in `nvmet.h` for PCI controller feature emulation.
