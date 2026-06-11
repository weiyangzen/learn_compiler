# Research: sources/bpf-next/drivers/remoteproc/st_slim_rproc.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/st_slim_rproc.c`
- Library-style ST SLIM-core remoteproc driver that other IP-specific drivers can allocate/use through exported `st_slim_rproc_alloc()` / `st_slim_rproc_put()`.
- Important symbols: register definitions for SLIM core/peripherals, `slim_rproc_start()/stop()`, `slim_rproc_da_to_va()` for exact-match internal memories, and `slim_clk_get()/enable()/disable()`.
- Dependencies: platform memory resources `"dmem"`, `"imem"`, `"slimcore"`, `"peripherals"`, common ELF loader helpers, and the public `linux/remoteproc/st_slim_rproc.h` data structure.
- Integration role: wraps SLIM-specific reset/clock/register sequencing while delegating firmware parsing/loading to common remoteproc ELF code; it registers directly with the remoteproc core from the exported allocator.
- Risks: `da_to_va` only matches when `da == bus_addr`, not arbitrary offsets within the region, so firmware/load addresses must align exactly with the base or translation fails; cleanup relies on the caller using `st_slim_rproc_put()`.
- Study notes: unlike full platform drivers, this file is reusable infrastructure for SLIM-based blocks rather than a standalone DT-bound probe path.
