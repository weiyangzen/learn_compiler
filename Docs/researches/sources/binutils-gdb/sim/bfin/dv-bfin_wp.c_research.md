# Research: sources/binutils-gdb/sim/bfin/dv-bfin_wp.c

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_wp.c`
- Purpose: Blackfin watchpoint register block model; explicitly marked as “mostly a stub.”
- Important symbols: `struct bfin_wp` mirrors the watchpoint MMR layout with instruction and data watchpoint arrays; `bfin_wp_io_write_buffer()` and `bfin_wp_io_read_buffer()` allow raw 32-bit access to most registers and clear `stat` on any write.
- Dependencies: simulator device framework, `dv_bfin_mmr_require_32`, `dv_bfin_mmr_invalid`, and size constant `BFIN_COREMMR_WP_SIZE`.
- Integration role: `attach_bfin_wp_regs()` maps the core watchpoint block; `dv_bfin_wp_descriptor` registers `"bfin_wp"` for the core device tree built in `machs.c`.
- Risks: no actual watchpoint-trigger logic exists, so this is configuration storage rather than functional debug hardware; the name table includes six `WPDA*`/`WPDACNT*` names while the struct models only `WPD_NUM == 2`, which is a visible maintenance mismatch even though access dispatch only accepts two entries.
- Study notes: this file is useful mainly for register ABI coverage and debugger interaction, not for behavior-faithful simulation.
