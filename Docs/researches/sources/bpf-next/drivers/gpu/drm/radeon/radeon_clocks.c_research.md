# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_clocks.c

Source group: `group-001787-84cabc946fc7`
Grouped report: `Docs/researches/groups/group-001787-84cabc946fc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_clocks.c`
- Purpose: clock discovery and legacy clock control fallback; fills PLL limits/default clocks from ATOMBIOS/COMBIOS/Open Firmware or generic heuristics, and implements older direct-engine/memory clock programming and clock-gating control.
- Important symbols/config: `radeon_legacy_get_engine_clock()`, `radeon_legacy_get_memory_clock()`, `radeon_read_clocks_OF()`, `radeon_get_clock_info()`, `calc_eng_mem_clock()`, `radeon_legacy_set_engine_clock()`, `radeon_legacy_set_clock_gating()`.
- Dependencies/integration: combines BIOS-derived PLL metadata with raw PLL/MMIO register reads/writes via `RREG32_PLL`/`WREG32_PLL`; defers first to `radeon_atom_get_clock_info()` or `radeon_combios_get_clock_info()`.
- Risks/study notes: heavy family/revision branching and hardcoded fallback PLL limits make this sensitive to undocumented variants. The legacy gating code directly toggles many block force-on bits; it is valuable for understanding old ASIC power behavior but also a likely source of hangs on misidentified hardware.
