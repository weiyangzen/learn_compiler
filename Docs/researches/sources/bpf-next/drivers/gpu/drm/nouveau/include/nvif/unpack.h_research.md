# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/unpack.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/unpack.h`
Two compact ABI-unpacking macros for versioned ioctl/object payloads. `nvif_unvers()` treats `-ENOSYS` plus exact-size payload as a supported empty version, while `nvif_unpack()` advances a data pointer past a versioned header and validates remaining payload with caller-supplied predicate `x`. Integration role is defensive parsing of variable-version binary interfaces; risk is macro assignment-in-condition style and dependence on caller-managed pointer/size lifetimes.
