# Research: sources/bpf-next/drivers/net/ethernet/8390/zorro8390.c

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/zorro8390.c`
- Purpose: Amiga Zorro-II NS8390/RTL8019AS driver for Ariadne II and X-Surf boards, embedding the older `lib8390.c` core directly.
- Important symbols/config: `cards[]` maps Zorro IDs to board names and register offsets; local NE register offsets are doubled for 16-bit spaced MMIO; core callbacks `zorro8390_reset_8390()`, `zorro8390_get_8390_hdr()`, `zorro8390_block_input()`, `zorro8390_block_output()`.
- Dependencies: Zorro bus, Amiga IRQ/memory helpers, and in-file inclusion of `lib8390.c`, which exports `__NS8390_init`, `__ei_interrupt`, `__ei_open`, etc. Uses `z_readb/z_writeb/z_readw/z_writew`.
- Integration role: `zorro8390_init_one()` matches supported boards, allocates an `ei` netdev, reserves MMIO, initializes the board via `zorro8390_init()`, and registers the netdev; removal frees IRQ, region, and netdev.
- Risks: shared legacy style with direct inclusion of `lib8390.c`, global `ei_status`, and hardware-timed RDC/reset loops. Per-board behavior is encoded by fixed offsets rather than discoverable resources.
- Study notes: unlike `xsurf100.c`, this file owns the full 8390 datapath itself rather than delegating to another MAC driver.
