# Research: sources/bpf-next/include/linux/fbcon.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fbcon.h`
- Purpose: fb console integration shim between generic fbdev and the framebuffer console implementation.
- Important symbols: lifecycle hooks like `fb_console_init/exit`, registration hooks `fbcon_fb_registered/unregistered`, mode/modelist update functions, blanking/remap/ioctl helpers.
- Dependencies/integration: depends on `CONFIG_FRAMEBUFFER_CONSOLE`; with the config off, all functions become trivial inline stubs so fbdev code can call them unconditionally.
- Risks/study notes: interface is intentionally thin and compile-time abstracted. When reviewing fb drivers, these hooks indicate where console coordination occurs.
