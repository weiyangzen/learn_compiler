# Research: sources/bpf-next/drivers/net/mdio/mdio-mux-multiplexer.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mux-multiplexer.c`
Purpose: MDIO mux implementation backed by the generic kernel multiplexer subsystem (`mux_control`).

Important symbols/config: `mdio_mux_multiplexer_switch_fn()` optionally deselects the current channel before selecting the desired one, tracked by `do_deselect`.

Dependencies/integration: Uses `devm_mux_control_get()` and then delegates MDIO child bus creation to `mdio_mux_init()`.

Risks/study notes: Deselect/select ordering is explicit and errors on deselect abort the switch. Removal also deselects if needed, so the mux API state is preserved across shutdown.
