# Research: sources/bpf-next/arch/parisc/include/asm/video.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/video.h`
Purpose: PA-RISC video primary-device hook.

Important symbols/configuration:
- Under `CONFIG_STI_CORE && CONFIG_VIDEO`, declares `video_is_primary_device()` and redefines macro to itself.

Dependencies/integration:
- Extends `asm-generic/video.h`.
- Likely used by console/framebuffer driver selection.

Risks/study notes:
- Feature only exists under paired config gates.
