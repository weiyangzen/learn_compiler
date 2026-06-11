# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ifb00d.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ifb00d.h`
GM200 VMM extension adds `bigpage` at object creation and keeps `vol/ro/priv/kind` mapping flags. It likely supports larger-page management introduced around Maxwell 2; risk is treating `bigpage` as universal when it is class-specific.
