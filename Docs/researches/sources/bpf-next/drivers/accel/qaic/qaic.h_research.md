# Research: sources/bpf-next/drivers/accel/qaic/qaic.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic.h`
- Purpose: central QAIC internal header defining device/user/BO/DBC structures, state enums, helpers, and cross-module function declarations.
- Important symbols: `struct qaic_device` owns PCI, MHI channels, DBC array, workqueues, reset/SSR bookkeeping, and DRM link; `struct dma_bridge_chan` models one DMA bridge channel with queue memory, state machine, and synchronization; `struct qaic_bo` adds SGT, slicing, DBC association, transfer completion, and perf timestamps to GEM objects; enums `dev_states` and `dbc_states` define lifecycle state machines.
- Dependencies: DRM GEM/DRM device, MHI, PCI, SRCU, workqueues, QAIC protocol structs such as `dbc_req` referenced elsewhere.
- Integration role: the backbone shared header for nearly every QAIC source file, exposing both object layout and subsystem entrypoints.
- Risks: many structs carry concurrent state protected by different primitives (`mutex`, `spinlock`, `SRCU`, completions, waitqueues), so ownership must be traced carefully; DBC state transitions and SSR sentinel handling are central to correctness.
- Study notes: macros show DBC MMIO layout (`QAIC_DBC_BASE`, `QAIC_DBC_OFF(i)`); function list outlines subsystem split: control path, data path, GEM/BO ioctls, IRQ polling, SSR hooks, and sysfs management.
