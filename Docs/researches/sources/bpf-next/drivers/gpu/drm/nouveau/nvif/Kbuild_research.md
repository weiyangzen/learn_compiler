# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/Kbuild

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/Kbuild`
Purpose: build manifest for the NVIF userspace-to-kernel interface support library inside nouveau. Important symbols/config: ordered `nvif-y` object list, including channel, usermode, VMM/MMU, display, and object transport pieces. Dependencies/integration: establishes which source files form the NVIF layer. Risks/study notes: channel/usermode files are generation-specific but compiled into one module.
