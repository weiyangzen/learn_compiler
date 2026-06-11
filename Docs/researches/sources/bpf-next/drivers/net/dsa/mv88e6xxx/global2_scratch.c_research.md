# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2_scratch.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2_scratch.c`
- Purpose: implements access to scratch/misc indirect registers, GPIO control helpers, external-SMI muxing, and serdes strap inspection.
- Important symbols: `mv88e6xxx_g2_scratch_read/write()` form the indirect access primitive; `mv88e6352_gpio_ops` exposes GPIO get/set data/dir/pctl; `mv88e6390_g2_scratch_gpio_set_smi()` and `mv88e6393x_g2_scratch_gpio_set_smi()` handle family-specific mux semantics.
- Integration: PCS init for 6352 uses `mv88e6352_g2_scratch_port_has_serdes()`; external SMI configuration and GPIO consumers depend on the exported ops.
- Risks and study notes: the 6390 SMI mux path contains strap-dependent inversion via `NO_CPU`; `mv88e6352_g2_scratch_gpio_set_pctl()` appears to use `(func & mask) << offset`, which is worth double-checking because `mask` already includes the shift.
