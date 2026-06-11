# Research: sources/bpf-next/arch/arm/mach-omap2/control.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/control.c`
- Purpose: central System Control Module access layer plus SoC-specific control-module init, save/restore, and suspend glue for OMAP2/3/AM43xx-class parts.
- Important symbols: `omap_ctrl_read{b,w,l}()` and `omap_ctrl_write{b,w,l}()` do aligned read-modify-write against `omap2_ctrl_base`; `omap2_control_base_init()` maps DT-matched SCM nodes; `omap_control_init()` wires control-backed clocks via `omap2_clk_provider_init()`.
- PM-specific pieces: OMAP3 scratchpad structs encode ROM-visible suspend resume metadata; `omap3_save_scratchpad_contents()` saves PRCM/SDRC state and ARM context pointer; `omap3_control_{save,restore}_context()` snapshots control registers around low-power entry/exit.
- AM43xx path: static `am43xx_control_reg_offsets[]` lists wakeup/control registers to preserve when off-mode is enabled; a CPU PM notifier saves/restores them on cluster enter/exit.
- Dependencies: DT matching, `of_iomap`, `syscon/regmap`, PRM/CM/SDRC helpers, CPU PM notifier chain, SoC revision/type helpers.
- Integration role: early boot sets the global control base used by many other files (`id.c`, display, PM); later init also exposes SCM clock registers as a clock provider.
- Risks/study notes: `omap3_ctrl_save_padconf()` busy-waits forever with no timeout; global `ctrl_data.mem` is mutated from DT match data; direct scratchpad writes bypass the generic accessors and assume fixed ROM ABI/layout.
