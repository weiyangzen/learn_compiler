# Research: sources/bpf-next/drivers/mux/mmio.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/mux/mmio.c`
- **Purpose:** Platform driver that models one or more mux controls as writable register bitfields via regmap/regmap_field.
- **Important symbols:** `struct mux_mmio` stores `fields` and suspend/resume `hardware_states`; DT property `mux-reg-masks` encodes `(register, mask)` pairs; `mux_mmio_get/set()` use `regmap_field_read/write`.
- **Dependencies:** OF, regmap, syscon, MMIO resource mapping, mux core, PM noirq hooks.
- **Integration role:** Builds `num_fields = count(mux-reg-masks)/2` independent mux controllers, each derived from a contiguous bitmask. Supports both `mmio-mux` via parent syscon and `reg-mux` via direct MMIO or parent regmap fallback.
- **Risks:** Masks must be contiguous (`GENMASK(msb, lsb)`); sparse masks are rejected. `mux->states = 1 << bits` can overflow for large fields, though visible code does not bound `bits`. Suspend/resume blindly saves/restores current hardware states without reconciling with mux core cached state.
- **Study notes:** `idle-states` is an indexed array parallel to controllers. Driver stores `mux_chip` in `dev_set_drvdata()` specifically for PM callbacks.
