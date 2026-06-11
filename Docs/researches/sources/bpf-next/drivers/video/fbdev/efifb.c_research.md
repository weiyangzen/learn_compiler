# Research: sources/bpf-next/drivers/video/fbdev/efifb.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/efifb.c`
EFI/UEFI generic framebuffer driver built on `screen_info`/`sysfb`, with optional BGRT boot-logo restoration, sysfs exposure of mode parameters, and memory-attribute-aware framebuffer mapping. Key symbols are `efifb_probe()`, `efifb_setcolreg()`, `efifb_destroy()`, `efifb_setup()`, the BGRT BMP parsing/display helpers, and the `efifb_groups` sysfs attributes. Dependencies include EFI memory map services, ACPI BGRT, DRM panel-orientation quirks, and platform `sysfb_display_info`; visible risks include process-global `mem_flags`/`request_mem_succeeded` state and an error-path size mismatch where `request_mem_region()` reserves `size_remap` but cleanup may release `size_total`.
