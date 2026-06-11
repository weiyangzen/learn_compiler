# Research: sources/bpf-next/drivers/video/logo/logo.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/logo/logo.c`
- Purpose: runtime selector for boot logos embedded in the kernel image.
- Important symbols/config: module param `nologo`; `logos_freed` flipped by `late_initcall_sync(fb_logo_late_init)`; exported `fb_find_logo(int depth)`.
- Dependencies: generated logo symbols such as `logo_linux_mono`, `logo_linux_vga16`, `logo_linux_clut224`, gated by config macros.
- Integration role: callers ask for a logo appropriate to framebuffer depth; function returns the best available compiled-in logo until init data is considered freed.
- Risks: logos are `__initdata`; code explicitly avoids use after late init by checking `logos_freed`; no runtime locking, but state is simple.
- Study notes: selection is depth-threshold based and later configs override earlier ones, so 8bpp prefers `clut224` if enabled.
