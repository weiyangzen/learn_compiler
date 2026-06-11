# Research: sources/bpf-next/drivers/video/fbdev/grvga.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/grvga.c`
- fbdev driver for Aeroflex Gaisler SVGACTRL; it parses built-in or custom modes, maps controller registers, allocates or maps framebuffer memory, supports y-panning, and programs timing/format registers directly.
- Important symbols are `struct grvga_regs`, `grvga_modedb`, `grvga_parse_custom()`, `grvga_check_var()`, `grvga_set_par()`, and the simple CLUT/pseudo-palette handling in `grvga_setcolreg()`.
- Risks/study notes: `grvga_check_var()` switches on `info->var.bits_per_pixel` instead of `var->bits_per_pixel`, so validation can use stale state; custom-mode parsing appears to pass the `custom...` prefix straight into numeric parsing; framebuffer memory allocated via `__get_free_pages()` is later freed with `kfree()`, which is a clear lifetime bug.
