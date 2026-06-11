# Research: sources/bpf-next/drivers/infiniband/hw/mthca/Kconfig

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/Kconfig`
- Purpose: Kconfig definitions for the legacy Mellanox `mthca` low-level InfiniBand driver and its optional debug build.
- Important symbols/configuration: `CONFIG_INFINIBAND_MTHCA` is a PCI-dependent tristate; `CONFIG_INFINIBAND_MTHCA_DEBUG` enables compiled-in verbose debugging and defaults to `y` under `EXPERT`.
- Dependencies: PCI subsystem and the general kernel RDMA build environment.
- Integration role: controls whether `ib_mthca.o` is built and whether runtime `debug_level` support exists.
- Risks: debug support increases code size and enables noisy trace paths if module parameters are turned on.
- Study notes: the help text explicitly names supported hardware families Tavor (`MT23108`) and Arbel (`MT25208`).
