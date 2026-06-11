# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_mn.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_mn.c`
- Purpose: MMU interval notifier support for userptr-backed Radeon BOs so GPU mappings are invalidated when CPU page tables change.
- Important symbols/configuration: `radeon_mn_register` installs `mmu_interval_notifier` over the BO size; `radeon_mn_invalidate` reserves the BO, waits for outstanding use, moves placement to `RADEON_GEM_DOMAIN_CPU`, and revalidates; `radeon_mn_unregister` removes the notifier.
- Dependencies/integration/risk notes: depends on Linux MMU notifier APIs, TTM placement/validation, and BO reservation/fencing. The in-file FIXME is important: the driver appears to rely on `get_user_pages` without a fully safe `mmu_interval_read_begin` pattern around PTE reads, so userptr synchronization remains a known correctness risk.
