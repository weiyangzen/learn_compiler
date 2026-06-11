# Research: sources/bpf-next/include/linux/mei_cl_bus.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mei_cl_bus.h`
Declares the MEI client bus interface exposed to client drivers. Key objects are `struct mei_cl_device`, `struct mei_cl_driver`, registration macros, synchronous/asynchronous send/recv APIs (including `vtag` and timeout variants), callback registration for RX and firmware notifications, enable/disable state helpers, DMA mapping, and the special `mei_cldev_send_gsc_command()` scatter-gather API.
Dependencies include device core, UUIDs, module ID tables, workqueues, and scatterlists. Integration role is the main bus contract between MEI core and client drivers; risks are async callback ordering, enable-state assumptions, timeout handling, and buffer ownership around DMA / SG command paths.
