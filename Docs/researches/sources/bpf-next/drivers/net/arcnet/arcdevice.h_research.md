# Research: sources/bpf-next/drivers/net/arcnet/arcdevice.h

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/arcdevice.h`
- **Purpose:** Shared ARCNET subsystem header defining debug controls, packet size/constants, hardware register flags, protocol plugin ABI, per-device private state, and helper macros.
- **Important symbols:** Debug flags `D_*`, `arc_printk`, `TIME`; payload size constants `MTU`, `MinTU`, `XMTU`; `struct ArcProto`; `struct arcnet_local`; hardware op table inside `arcnet_local.hw`; exported core functions like `alloc_arcdev`, `arcnet_open`, `arcnet_interrupt`.
- **Dependencies:** Kernel netdevice, workqueue, interrupt, timing, and ARCNET UAPI types from `linux/if_arcnet.h`.
- **Integration role:** This is the central ABI between ARCNET core, protocol modules, and chipset drivers. Most ARCNET `.c` files in this subset depend on it.
- **Risks:** Many macros directly encode hardware semantics; misuse of `offset` or payload thresholds easily corrupts packet handling. `arcnet_local` is large and shared across many code paths, so field invariants matter.
- **Study notes:** `ArcProto` is the key abstraction: protocol modules only need RX/header/TX callbacks, while hardware drivers fill the nested `hw` ops.
