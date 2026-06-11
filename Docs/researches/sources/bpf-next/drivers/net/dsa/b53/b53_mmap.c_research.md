# Research: sources/bpf-next/drivers/net/dsa/b53/b53_mmap.c

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/b53/b53_mmap.c`
- Purpose: MMIO-backed B53 transport driver, mainly for BCM63xx-style integrated switches.
- Important symbols: `b53_mmap_read*/write*()` map B53 page/register space directly onto memory, with optional big-endian access via platform data. `struct b53_mmap_priv` also tracks syscon/regmap-based PHY power control state.
- Dependencies/integration: integrates with platform devices, OF resource mapping, `syscon`/`regmap` for EPHY/GPHY enable bits, and passes `b53_mmap_ops` to the shared core. `b53_mmap_probe_of()` synthesizes `b53_platform_data` from DT, including enabled port bitmap from `ports` child nodes.
- Risks/study notes: PHY accessors intentionally return `-EIO`; this backend is about switch register access plus out-of-band PHY power gating, not direct MDIO reads. Endianness and odd-alignment checks matter here because different register widths are read directly from mapped memory.
