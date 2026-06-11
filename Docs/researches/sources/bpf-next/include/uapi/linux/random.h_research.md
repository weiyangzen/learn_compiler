# Research: sources/bpf-next/include/uapi/linux/random.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/random.h`
- Purpose/integration: ioctl and flag definitions for the kernel RNG plus one newer struct for vDSO-style `vgetrandom` state allocation.
- Key symbols/deps: depends on `linux/types.h`, `linux/ioctl.h`, `linux/irqnr.h`; defines `RND*` ioctls, `struct rand_pool_info`, `GRND_*` flags for `getrandom(2)`, and `struct vgetrandom_opaque_params`.
- Risks/study notes: comments mark `RNDGETPOOL` as removed historically but constant remains; `GRND_RANDOM` is documented as having no effect in this snapshot, which is an important semantic note for userspace.
