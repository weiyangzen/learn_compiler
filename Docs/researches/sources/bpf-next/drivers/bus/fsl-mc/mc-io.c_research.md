# Research: sources/bpf-next/drivers/bus/fsl-mc/mc-io.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/mc-io.c`
- Purpose: lifecycle management for `struct fsl_mc_io`, the mapped MC portal object used to issue firmware commands, including dynamic DPMCP-backed portal allocation from a resource pool.
- Important symbols: `fsl_create_mc_io()`, `fsl_destroy_mc_io()`, `fsl_mc_portal_allocate()`, `fsl_mc_portal_free()`, plus private `fsl_mc_io_set_dpmcp()/unset_dpmcp()`.
- Dependencies/integration: depends on DPMCP open/close commands, devm-managed memory/io mapping, MC bus resource allocator (`fsl_mc_resource_allocate/free()`), and Linux device links for consumer tracking.
- Risks/study notes: `fsl_mc_portal_allocate()` assumes `regions[0]` on a DPMCP is the usable portal MMIO region. Version gating on DPMCP is strict. Portal free returns the underlying `FSL_MC_POOL_DPMCP` resource, so any leaked `mc_io` leaks scarce firmware portal capacity.
