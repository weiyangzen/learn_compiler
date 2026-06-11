# Research: sources/bpf-next/include/sound/hda_hwdep.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hda_hwdep.h`
- Defines the HD-audio hwdep userspace ABI for raw verb access.
- Important symbols: verb packing via `HDA_VERB()`, `struct hda_verb_ioctl`, and ioctls `HDA_IOCTL_PVERSION`, `HDA_IOCTL_VERB_WRITE`, `HDA_IOCTL_GET_WCAP`.
- Dependencies: kernel ioctl encoding and UAPI-sized integer types.
- Integration role: used by hwdep implementations to expose low-level codec debugging/programming hooks.
- Risks/study notes: this is effectively privileged hardware poking; ABI is compact and stable-looking, so field layout and ioctl numbers are compatibility-sensitive.
