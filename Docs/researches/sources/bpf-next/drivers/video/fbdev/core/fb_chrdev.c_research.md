# Research: sources/bpf-next/drivers/video/fbdev/core/fb_chrdev.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_chrdev.c`
Purpose: implements the legacy `/dev/fb*` character device ABI, wiring read/write/ioctl/mmap/open/release to the currently registered `fb_info`. Important symbols/config: `file_fb_info()`, `do_fb_ioctl()`, compat-ioctl translation structs, `fb_open()/fb_release()`, `fb_register_chrdev()`, and `fb_fops`. Dependencies/integration: coordinates with `registered_fb[]`, console locking, `fbcon_*` helpers, deferred I/O hooks, and per-driver fbops. Risks: concurrency is subtle because file handles pin an `fb_info` yet must revalidate against the current minor mapping, ioctl paths mix console and fb locks, and compat translation manually rewrites pointer-bearing structs. Study notes: this is the main userspace ABI surface; study it first when reasoning about observable fbdev behavior.
