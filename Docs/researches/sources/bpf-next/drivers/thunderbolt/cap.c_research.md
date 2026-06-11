# Research: sources/bpf-next/drivers/thunderbolt/cap.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thunderbolt/cap.c`
- Purpose: capability-list traversal helpers for Thunderbolt switch and port configuration spaces.
- Important symbols: `tb_port_next_cap()`, `tb_port_find_cap()`, `tb_switch_next_cap()`, `tb_switch_find_cap()`, `tb_switch_find_vse_cap()`, plus legacy helpers `tb_port_enable_tmu()` and `tb_port_dummy_read()`.
- Dependencies: `tb.h`; uses low-level `tb_port_read`, `tb_sw_read`, `tb_sw_write`, and switch-family predicates such as `tb_switch_is_light_ridge()`.
- Integration role: shared discovery layer used by higher-level code to locate PHY/TMU/VSE/USB4 capabilities before reading or programming them.
- Risks: legacy Light Ridge/Eagle Ridge require temporary TMU-access enablement and a post-walk dummy read to avoid stale data; missing those quirks would corrupt capability parsing. Unknown switch capability IDs return `-EINVAL`.
- Study notes: switch VSE headers can be short or long form; traversal handles both by inspecting `extended_short.length`.
