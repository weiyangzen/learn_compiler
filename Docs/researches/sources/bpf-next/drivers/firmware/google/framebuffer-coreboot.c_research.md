# Research: sources/bpf-next/drivers/firmware/google/framebuffer-coreboot.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/framebuffer-coreboot.c`
Purpose: register a framebuffer platform device from a coreboot framebuffer table entry when generic sysfb did not already handle one. Important symbols are PCI-parent discovery helpers, `framebuffer_probe()`, the `CB_TAG_FRAMEBUFFER` id table, and the conditional path for `coreboot-framebuffer` vs legacy `simple-framebuffer`. Dependencies: coreboot bus, sysfb, PCI resource matching, simplefb formats, and optionally DRM coreboot DRM. Integration role: fallback firmware framebuffer provider for coreboot systems. Risks/study notes: it refuses to act if `screen_info` is already active; pixel format matching is table-driven and returns `-ENODEV` if no simplefb format matches.
