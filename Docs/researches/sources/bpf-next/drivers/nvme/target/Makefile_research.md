# Research: sources/bpf-next/drivers/nvme/target/Makefile

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/target/Makefile`
- Purpose: Build composition for the NVMe target subsystem and transport modules.
- Important symbols/configuration:
  - `obj-*` lines define top-level modules: `nvmet.o`, `nvme-loop.o`, `nvmet-rdma.o`, `nvmet-fc.o`, `nvmet-tcp.o`, `nvmet-pci-epf.o`, etc.
  - `nvmet-y` lists the core target objects: `core.o`, `configfs.o`, `admin-cmd.o`, `fabrics-cmd.o`, `discovery.o`, backends, reservations.
  - Feature-conditioned object inclusion ties directly to Kconfig: `debugfs.o`, `passthru.o`, `zns.o`, auth files, `trace.o`.
  - `ccflags-y += -I$(src)` makes local headers visible.
- Dependencies:
  - Entirely driven by Kconfig symbols such as `CONFIG_NVME_TARGET_AUTH`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_TRACING`.
- Integration role:
  - Defines the final object graph, which is critical for understanding which source files participate in a given build.
- Risks / tricky areas:
  - Optional files like `zns.o` and `trace.o` disappear entirely when the matching config is off; source-level references must be guarded accordingly.
- Study notes:
  - Useful as a map of the target subsystem’s internal decomposition before reading implementation files.
