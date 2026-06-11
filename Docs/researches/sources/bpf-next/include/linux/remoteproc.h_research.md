# Research: sources/bpf-next/include/linux/remoteproc.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/remoteproc.h`
Purpose: the main public interface for the remoteproc framework, covering firmware resource tables, remote memory descriptors, device ops, lifecycle state, crash/coredump support, virtio integration, and the central `struct rproc`. Important symbols include packed firmware ABI structs (`resource_table`, `fw_rsc_*`), `struct rproc_ops`, `enum rproc_state`, `enum rproc_crash_type`, `struct rproc_mem_entry`, `struct rproc_subdev`, `struct rproc_vdev`, and APIs like `rproc_alloc()`, `rproc_add()`, `rproc_boot()`, `rproc_shutdown()`, and coredump helpers. Dependencies span device model, firmware loading, virtio, IOMMU-facing address translation, IDR, workqueues, debugfs, character devices, and DT. Risks are high because this header defines both host/firmware ABI and platform-driver contracts: packed layout must remain stable, resource validation is security-sensitive, and many callbacks are optional but semantically critical.
