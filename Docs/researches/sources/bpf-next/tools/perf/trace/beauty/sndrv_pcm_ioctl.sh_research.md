# Research: sources/bpf-next/tools/perf/trace/beauty/sndrv_pcm_ioctl.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/sndrv_pcm_ioctl.sh`
Same pattern as the control generator, but for `'A'` `SNDRV_PCM_IOCTL_*` commands. It is intentionally narrow: only the PCM ioctl subset is extracted even though `asound.h` contains many other ALSA ioctl families.
