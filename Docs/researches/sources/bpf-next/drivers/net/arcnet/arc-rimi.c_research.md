# Research: sources/bpf-next/drivers/net/arcnet/arc-rimi.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/arc-rimi.c`
- **Purpose:** Driver for fully memory-mapped ARCNET RIM I COM90xx cards.
- **Important symbols/configuration:** `arcrimi_probe/found/reset/status/command/copy_*`; module params `node`, `io` (used as shared-memory base), `irq`, `device`; boot param `arcrimi=`.
- **Dependencies:** Memory resource reservation, `ioremap`, IRQ allocation, ARCNET core (`alloc_arcdev`, `arcnet_interrupt`), COM9026 register definitions.
- **Integration role:** Fills `arcnet_local.hw` ops with RIM I-specific implementations and registers one netdevice.
- **Risks:** No autoprobe beyond user-supplied memory/IRQ/node; probe comments explicitly say reset/node-ID discovery are not automatic. Mirror-size detection and memory remapping logic are hardware-specific and failure-prone. `arcrimi_reset()` uses a fake reset write to `-0x800` offset relative to mapped base, so address math is delicate.
- **Study notes:** This is a classic legacy single-device module with one global `my_dev`; not multi-instance friendly in modern terms.
