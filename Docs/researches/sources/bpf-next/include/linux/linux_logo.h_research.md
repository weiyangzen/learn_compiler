# Research: sources/bpf-next/include/linux/linux_logo.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/linux_logo.h`
Declares boot logo types, `struct linux_logo`, and exported built-in logo objects plus `fb_find_logo()` and optional extra-logo append support. It depends on `linux/init.h`.

Integration role is framebuffer/boot splash support. ABI risk is low, but the logo struct layout is fixed and CLUT handling is type-specific (`LINUX_LOGO_CLUT224` only uses `clut/clutsize`).
