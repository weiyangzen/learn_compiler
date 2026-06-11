# Research: sources/bpf-next/include/linux/hisi_acc_qm.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hisi_acc_qm.h`
- Purpose: common infrastructure header for HiSilicon accelerator queue manager devices, covering MMIO register layout, mailbox/doorbell protocols, debug/error structures, PF/VF/SR-IOV state, queue pair objects, and exported control helpers.
- Important symbols: many register offsets/bitfields (`QM_*`, `AXUSER_*`, doorbell/mailbox/cache/shaper constants), state enums (`qm_state`, `qp_state`, hardware versions, function types, capability bits), major structs (`hisi_qm`, `hisi_qp`, `qm_debug`, `hisi_qm_err_*`, cap tables, DMA buffers, reserved xQC buffers), parameter setters (`vfs_num_set`, `mode_set`), list helpers, and a broad API surface for init/start/stop/reset/SR-IOV/debug/algorithm registration/SGL mapping.
- Dependencies/integration: pulls in PCI, module/debugfs, DMA, iopoll, IDR, workqueues, UACCE, crypto-registration hooks, VFIO migration hooks, and device-specific queue/control structure types declared elsewhere.
- Risks: this is hardware-contract-heavy and concurrency-heavy: resets, PM, SR-IOV, mailbox, queue ownership, and error isolation all coexist. Many structure members refer to opaque types defined elsewhere (`qm_sqc`, `qm_cqc`, `qm_eqe`, etc.), so correct memory layout is externally constrained.
- Study notes: read this in layers: hardware registers/protocol, persistent device object `hisi_qm`, per-queue object `hisi_qp`, then exported lifecycle/control APIs. The inline module-param validators show supported runtime knobs.
