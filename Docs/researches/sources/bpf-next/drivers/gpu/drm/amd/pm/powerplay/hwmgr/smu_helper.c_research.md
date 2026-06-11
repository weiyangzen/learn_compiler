# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu_helper.c

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu_helper.c`
- Purpose: shared helper library for powerplay hwmgr code: VID/VDD conversions, PPT/voltage table copying and trimming, register polling, DPM-table utilities, EVV lookups, interrupt processing, Atom table access, and watermark serialization.
- Important symbols/config: `convert_to_vid()`/`convert_to_vddc()` use the standard 6.2V minus VID-step conversion; wait helpers spin on `hwmgr->usec_timeout`; `phm_trim_voltage_table()` deduplicates voltage entries; `smu9_register_irq_handlers()` registers thermal and GPIO19 CTF interrupts; `smu_set_watermarks_for_clocks_ranges()` fills a compact little-endian `watermarks` table.
- Dependencies/integration: this file sits under many generations, touching `pp_hwmgr`, AtomBIOS parsing, CGS register IO, amdgpu IRQ plumbing, delayed work, and orderly shutdown on critical thermal faults.
- Risks/study notes: `phm_get_lowest_enabled_level()` assumes `mask != 0`; IRQ registration allocates an `amdgpu_irq_src` with no visible teardown in this subset; error conventions vary (`-1`, `-ETIME`, `-EINVAL`); `VOLTAGE_SCALE` is an external compile-time dependency.
