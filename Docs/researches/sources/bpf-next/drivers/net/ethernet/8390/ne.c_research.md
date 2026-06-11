# Research: sources/bpf-next/drivers/net/ethernet/8390/ne.c

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/ne.c`
- Purpose: ISA/ISAPnP NE1000/NE2000-family NS8390 driver using programmed I/O, not shared memory. It handles probing, reset, remote-DMA packet moves, module/device lifecycle, and power management.
- Important symbols/config: `MAX_NE_CARDS`, module params `io[]`, `irq[]`, `bad[]`, `ne_msg_enable`; probe helpers `do_ne_probe()`, `ne_probe_isapnp()`, `ne_probe1()`; data-move/reset hooks `ne_reset_8390()`, `ne_get_8390_hdr()`, `ne_block_input()`, `ne_block_output()`. Compile-time toggles include `SUPPORT_NE_BAD_CLONES`, `NE_SANITY_CHECK`, `NE_RW_BUGFIX`, `PACKETBUF_MEMSIZE`.
- Dependencies: Linux netdev/platform/ISA PnP APIs, low-level port I/O, and the shared 8390 core via `8390.h` (`alloc_eip_netdev()`, `NS8390p_init()`, `eip_interrupt`, `eip_netdev_ops`, global `ei_status`).
- Integration role: binds as platform driver `ne_driver`; module init may create synthetic platform devices for configured ISA slots, then probes ports or PnP IDs and registers a `net_device`.
- Risks: heavy reliance on the global `ei_status` means per-device isolation is weak; `ei_status.priv` stores PnP state globally, so multi-device behavior is subtle. Probe/reset logic uses timing-sensitive busy waits and card-signature heuristics, including “bad clone” fallback paths.
- Study notes: the driver distinguishes 8-bit vs 16-bit cards by duplicated SAPROM reads, adjusts buffer page layout accordingly, and uses remote DMA completion (`ENISR_RDC`) plus reset acknowledgment as core liveness checks.
