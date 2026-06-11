# Research: sources/bpf-next/drivers/clk/meson/clk-phase.h

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/clk-phase.h`
- Purpose: declares data layouts for the phase clock implementations.
- Important symbols/config: `struct meson_clk_phase_data`, `struct meson_clk_triphase_data`, `struct meson_sclk_ws_inv_data`, and exported ops declarations.
- Dependencies: `parm.h` and CCF types.
- Integration role: lets SoC/audio clock files describe which register fields hold phase and inversion state while reusing the common ops in `clk-phase.c`.
- Risks: these structs encode synchronization assumptions; using the wrong one for hardware would make init/set_phase write unintended companion fields.
- Study notes: the header is small but reveals the three supported hardware shapes: single field, replicated 3-field phase, and phase-plus-inverted-word-select.
