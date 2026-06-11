# Research: sources/bpf-next/sound/hda/common/hwdep.c

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/hwdep.c`
Implements the codec hwdep character-device interface for raw user-space access to verbs and widget capability cache.

Important symbols:
- `verb_write_ioctl()` executes a raw verb assembled from user input and returns the result.
- `get_wcap_ioctl()` exposes cached widget caps, with explicit bounds checking and `array_index_nospec()` to avoid speculative out-of-bounds access.
- `hda_hwdep_ioctl()` handles `HDA_IOCTL_PVERSION`, `HDA_IOCTL_VERB_WRITE`, and `HDA_IOCTL_GET_WCAP`.
- `hda_hwdep_open()` requires `CAP_SYS_RAWIO`.
- `snd_hda_create_hwdep()` registers `SNDRV_HWDEP_IFACE_HDA`, installs ioctl handlers, and attaches sysfs groups from `snd_hda_dev_attr_groups`.

Dependencies and integration:
- Depends on codec core, hwdep ABI declarations from `<sound/hda_hwdep.h>`, and `hda_local.h`.
- `codec.c` calls `snd_hda_create_hwdep()` during codec device setup.

Risks and study notes:
- Raw verb access is intentionally privileged; mistakes here can directly perturb codec state.
- Only widget caps come from cache; raw verbs can read live hardware state and bypass higher-level synchronization expectations.
