# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_channels.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_channels.h`
- Purpose: declares HGSMI channel numeric IDs.
- Important symbols: `HGSMI_CH_HGSMI`, `HGSMI_CH_VBVA`, seamless/OpenGL channels, and string-mapped range `HGSMI_CH_STRING_FIRST..LAST`.
- Dependencies/configuration: consumed by HGSMI command constructors across the driver.
- Integration role: channel routing metadata for host command dispatch.
- Risks: protocol ABI only; code here is declarative.
- Study notes: `HGSMI_CH_VBVA` is the dominant channel used in this subset.
