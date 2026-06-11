# Research: sources/bpf-next/arch/x86/boot/video-vesa.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/video-vesa.c`
VESA backend that probes available VBE modes, classifies them as text or graphics, sets selected modes via BIOS calls, and for graphics mode stores framebuffer/EDID/PM info back into `boot_params.screen_info`. It depends heavily on exact VBE ABI structures and `CONFIG_BOOT_VESA_SUPPORT`/`CONFIG_FIRMWARE_EDID`; risk is BIOS variability and the split between text and LFB graphics initialization paths.
