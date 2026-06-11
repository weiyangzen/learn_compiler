# Research: sources/bpf-next/include/linux/swap_cgroup.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/swap_cgroup.h`
- Purpose: memcg+swap interface for recording and querying swap entry ownership by cgroup.
- Important symbols/config: `swap_cgroup_record()`, `swap_cgroup_clear()`, `lookup_swap_cgroup_id()`, `swap_cgroup_swapon()`, `swap_cgroup_swapoff()`. Full behavior exists only when both `CONFIG_MEMCG` and `CONFIG_SWAP` are enabled.
- Dependencies/integration: includes `swap.h`; used by swap allocation/freeing and memcg charging paths.
- Risks/study notes: when configs are off, all helpers devolve to no-ops/default values, so callers must not infer feature presence from successful calls alone. Ownership width is `unsigned short`, which matters if studying ID packing limits.
