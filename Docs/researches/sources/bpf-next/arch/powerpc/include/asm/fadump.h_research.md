# Research: sources/bpf-next/arch/powerpc/include/asm/fadump.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fadump.h`
- Purpose: public PowerPC fadump interface exported to the rest of the kernel.
- Important symbols: `crashing_cpu`, `setup_fadump()`, `is_fadump_active()`, `should_fadump_crash()`, `crash_fadump()`, `fadump_cleanup()`, `fadump_setup_param_area()`, `fadump_append_bootargs()`, `early_init_dt_scan_fw_dump()`, `fadump_reserve_mem()`, `fadump_cma_init()`.
- Dependencies/integration: almost everything is gated by `CONFIG_FA_DUMP`; preserve-only flows still expose early DT scan and reservation when either `CONFIG_FA_DUMP` or `CONFIG_PRESERVE_FA_DUMP` is set; CMA hook appears only with `CONFIG_CMA`.
- Risks/study notes: non-fadump builds get inline no-op stubs, so callers can compile unconditionally; behavior differences are entirely configuration-driven.
