# Research: sources/bpf-next/include/linux/kobj_map.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kobj_map.h`
- Purpose: object-mapping interface keyed by `dev_t`, used to map device numbers to `kobject` instances via probe callbacks.
- Important symbols/config: `kobj_probe_t` callback signature is `struct kobject *(dev_t, int *, void *)`. Core operations are `kobj_map()`, `kobj_unmap()`, `kobj_lookup()`, and `kobj_map_init()`.
- Integration role: likely used by block/char device infrastructure to route major/minor lookups to owning kernel objects.
- Risks/study notes: this header is intentionally abstract; ownership/lifetime rules for returned `kobject *` are not explained here and need implementation review.
