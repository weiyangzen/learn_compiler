# Research: sources/bpf-next/drivers/net/ethernet/natsemi/sonic.c

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/natsemi/sonic.c`
Purpose: Shared SONIC Ethernet core implementation included by platform-specific frontends. It owns descriptor memory layout, open/close/init, TX/RX handling, multicast CAM programming, interrupt processing, and stats.

Important symbols/configuration:
- `sonic_msg_init()` initializes netif debug state from module param `sonic_debug`.
- `sonic_alloc_descriptors()` allocates one coherent block and slices it into CDA/TDA/RDA/RRA regions; layout must remain within one 64K boundary.
- `sonic_open()` allocates RX skbs, maps them for DMA, then calls `sonic_init()`.
- `sonic_init()` fully reprograms SONIC state: reset, resource area, RX descriptors, TX descriptors, CAM, RCR/TCR/IMR, RX enable.
- `sonic_send_packet()` appends a transmit descriptor, maps the skb, updates EOL ownership, and kicks TX.
- `sonic_interrupt()` handles RX, TX completion, error bits, counter overruns, and bus retry shutoff while holding `lp->lock`.
- `sonic_rx()` swaps used RX buffers with fresh allocations and advances RRA/RDA pointers.
- `sonic_multicast_list()` either enables promiscuous/all-multicast or loads up to 15 multicast addresses into the CAM, synchronizing against TX/CAM command overlap.

Dependencies:
- Requires `sonic.h` for register/descriptor definitions and platform-provided `SONIC_READ/SONIC_WRITE`.
- Expects `struct sonic_local` to be `netdev_priv()` and platform wrapper to fill `lp->device`, `dma_bitmode`, base register macros, and IRQ plumbing.

Integration role:
- Core reusable SONIC logic shared by Macintosh and Xtensa frontends via textual inclusion.
- Encapsulates most hardware behavior while leaving bus/register access and discovery to platform files.

Risks:
- Inclusion-based reuse means compile context defines behavior; wrong `SONIC_READ/WRITE` or `SONIC_RBSIZE` changes semantics globally for an includer.
- RX refill is per-packet replacement, so allocation failure directly becomes drop/reuse behavior.
- The lock must simultaneously protect shared ring state and reentrant interrupt handling for multi-IRQ macsonic.
- Some descriptor/address handling assumes 16-bit register fields assembled into 32-bit DMA addresses; mistakes here are catastrophic.

Study notes:
- Read with `sonic.h`; most magic numbers are descriptor-field offsets, not C struct members.
- The EOL-handling pattern for both RX and TX is central to understanding resource ownership.
