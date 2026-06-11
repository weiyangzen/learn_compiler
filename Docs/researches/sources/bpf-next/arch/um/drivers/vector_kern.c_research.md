# Research: sources/bpf-next/arch/um/drivers/vector_kern.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/vector_kern.c`
Purpose: high-performance UML network driver using vectorized `sendmmsg`/`recvmmsg` I/O and multiple transport types. It manages device creation, NAPI, per-direction queues, BPF attachment, ethtool ops, transport-specific buffering, and mconsole-driven dynamic add/remove.

Important symbols/configuration: `struct vector_device`; queue helpers `vector_enqueue`, `vector_send`, `vector_mmsg_rx`, `create_queue`, `destroy_queue`; feature parsing helpers (`get_mtu`, `get_depth`, `get_transport_options`, `get_bpf_file`, `get_bpf_flash`); netdev ops/open/close/poll/timeout; command-line parsing via `vecN:...` and late device creation in `vector_init()`.

Dependencies/integration: depends on `vector_user.h` APIs, transport formatting/verification from `vector_transports.c`, mconsole device registration, platform devices, NAPI, ethtool, and BPF helpers.

Risks/study notes: this is the densest driver in the subset. Queueing is custom and uses atomic depth plus separate head/tail locks; correctness depends on the exact producer/consumer discipline. Several failure paths call `vector_net_close()` after partial initialization, so destructor coverage is critical. There is a likely type/logic bug in `build_gre_transport_data()` in the transport file, and this driver depends on that metadata.
