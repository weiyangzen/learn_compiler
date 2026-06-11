# Research: sources/bpf-next/drivers/thunderbolt/tunnel.c

Source group: `group-003371-a175a2a4f3a5`
Grouped report: `Docs/researches/groups/group-003371-a175a2a4f3a5_research.md`

## `sources/bpf-next/drivers/thunderbolt/tunnel.c`
- Purpose: core implementation of Thunderbolt tunnel discovery, allocation, activation, bandwidth management, and credit initialization for PCIe, DP, DMA, and USB3 tunnels.
- Important symbols: tunnel/path constants (`TB_PCI_HOPID`, `TB_DP_*`, `TB_DMA_CREDITS`, `TB_DPRX_TIMEOUT`), allocators/discovery APIs `tb_tunnel_alloc_*()` / `tb_tunnel_discover_*()`, lifecycle `tb_tunnel_activate()` / `tb_tunnel_deactivate()`, bandwidth methods, and many transport-specific helpers.
- Configuration/module parameters: `dprx_timeout`, `dma_credits`, and `bw_alloc_mode` are runtime tunables that directly affect DPRX polling, DMA credit reservation, and USB4 DP bandwidth allocation mode.
- Dependencies: Linux workqueues, kref/list/slab/time helpers, `"tunnel.h"`, `"tb.h"`, many hardware helpers (`tb_path_alloc/discover/activate`, `tb_*_port_enable`, `usb4_*` bandwidth/config routines, ACPI policy gates like `tb_acpi_may_tunnel_*()`).
- Integration role: this is the behavioral center of Thunderbolt data-path setup. It translates topology plus policy into concrete hop paths, hardware enablement, credit accounting, user-visible events, and optional dynamic bandwidth adjustment.
- Risks: large surface area with several protocol-specific state machines. DP is particularly complex: capability exchange, CM handshake, optional bandwidth-allocation mode, delayed DPRX completion, and async callback/refcount handling. DMA credit reservation mutates per-port accounting and must unwind cleanly on failure. Discovery paths intentionally tolerate partial tunnels before cleanup.
- Study notes: the file is easiest to follow by transport: PCIe/DP/DMA/USB3 each have a self-contained block with common tunnel lifecycle hooks. The KUnit file exercises many of these code paths and is a good companion when studying this implementation.
