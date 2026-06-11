# Research: sources/bpf-next/drivers/video/fbdev/fsl-diu-fb.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/fsl-diu-fb.c`
Large multi-plane Freescale DIU driver that exposes five fbdev instances (plane 0 plus AOIs for planes 1/2), manages descriptor chains, gamma tables, hardware cursor memory, EDID-backed mode selection, sysfs monitor-port switching, ioctls for AOI/pixfmt/alpha/chroma, and DIU IRQ handling. Key structures are `struct mfb_info` and `struct fsl_diu_data`; key functions are `install_fb()`, `fsl_diu_set_par()`, `fsl_diu_enable_panel()/disable_panel()`, `fsl_diu_cursor()`, `fsl_diu_ioctl()`, and the OF platform probe/init path. Dependencies include `linux/fsl-diu-fb.h`, `edid.h`, OF IRQ/address parsing, and platform `diu_ops`; the clearest visible risk is sleeping work under `diu_lock` in `fsl_diu_open()` because it calls `fsl_diu_set_par()`, which can allocate/free memory and take `mm_lock`.
