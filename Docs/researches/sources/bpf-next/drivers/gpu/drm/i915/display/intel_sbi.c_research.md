# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi.c

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi.c`
- Purpose: serializes and executes IOSF Sideband Interface transactions for display-side registers behind the SBI transport.
- Important symbols/config: `intel_sbi_rw()` is the core engine; it polls `SBI_CTL_STAT` for ready/busy, writes address/data, chooses command encoding from `enum intel_sbi_destination`, and reports timeout/failure; public helpers are `intel_sbi_read()`, `intel_sbi_write()`, lock/unlock, and init/fini.
- Dependencies and integration: depends on firmware-safe display register accessors from `intel_de.h` and bit definitions from `intel_sbi_regs.h`; callers are expected to hold `display->sbi.lock`, and the function asserts that.
- Risks and study notes: `intel_sbi_read()`/`write()` do not propagate transaction errors to callers, so failed reads silently return `0`; command selection mixes destination-specific opcodes with an extra write bit rather than using dedicated write op constants, which is worth checking when auditing SBI users.
