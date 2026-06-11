# Research: sources/bpf-next/drivers/video/fbdev/core/fb_cmdline.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_cmdline.c`
Purpose: boot-option parser shim that maps `video=<name>:<options>` into fbdev-facing semantics. Important symbols/config: only exported API is `fb_get_options()`, which delegates to `__video_get_options()`, treats `offb` specially, duplicates the option string, and returns `0` for enabled / `1` for disabled. Dependencies/integration: depends on `<video/cmdline.h>` and is called by many drivers during probe/init. Risks: return convention is intentionally odd for historical compatibility, so callers that expect standard kernel success/error semantics can be misleading to read. Study notes: note the explicit handling of `"off"` prefixes and optional allocation ownership.
