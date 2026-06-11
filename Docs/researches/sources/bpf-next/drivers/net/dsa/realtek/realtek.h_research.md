# Research: sources/bpf-next/drivers/net/dsa/realtek/realtek.h

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/realtek.h`
Purpose: central shared header for Realtek DSA support, defining the common private object, chip ops/variant abstractions, VLAN/MIB helper structs, and exported helper prototypes.

- Important symbols: `struct realtek_priv`, `struct realtek_ops`, `struct realtek_variant`, `struct rtl8366_vlan_mc`, `struct rtl8366_vlan_4k`, `struct rtl8366_mib_counter`, helper prototypes like `rtl8366_*`, exported variants `rtl8366rb_variant`, `rtl8365mb_variant`.
- Dependencies: PHY, platform device, GPIO, reset control, DSA.
- Integration role: this is the interface contract between common Realtek infrastructure, transport backends (`realtek-mdio.c`, `realtek-smi.c`), and chip-specific logic.
- Design model: `realtek_priv` mixes transport resources, regmaps (locked and nolock), DSA switch state, IRQ domain, variant pointers, VLAN state, and per-chip opaque storage. `realtek_ops` is the per-chip behavioral vtable; `realtek_variant` binds it to transport timing and DSA/phylink ops.
- Risks: shared state is broad and mutation-heavy; transport, chip, and DSA lifecycles all converge on `realtek_priv`. Correctness depends on consistent lock discipline around `map_lock`, `lock`, and bus-level synchronization implemented elsewhere.
- Study notes: this header shows Realtek’s layering clearly: transport-specific register access under a generic per-chip ops table, with DSA-facing behavior supplied by variant data and helper libraries.
