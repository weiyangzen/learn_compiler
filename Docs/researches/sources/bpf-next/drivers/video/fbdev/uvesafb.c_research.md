# Research: sources/bpf-next/drivers/video/fbdev/uvesafb.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/uvesafb.c`
- Purpose: VBE 2.0+ framebuffer driver that delegates BIOS calls to a userspace helper (`v86d`) over the connector netlink API, then exposes a normal `fbdev` device.
- Important symbols/configuration: `uvesafb_cn_callback()` handles helper replies; `uvesafb_exec()` serializes a VBE task into `struct cn_msg`; `uvesafb_vbe_*` covers VBE info/mode/EDID/state operations; `uvesafb_ops` wires fbdev callbacks; module params include `scroll`, `mtrr`, `blank`, `nocrtc`, `noedid`, `vram_remap`, `vram_total`, `maxclk/maxhf/maxvf`, `mode_option`, `vbemode`, `v86d`.
- Dependencies: fbdev core, connector/netlink, `video/uvesafb.h` VBE task ABI, `video/edid.h`, platform device/driver plumbing, x86 VGA/PMI helpers on relevant builds, and an external `/sbin/v86d` userspace binary.
- Integration role: This is the dynamic VBE path compared with plain `vesafb`: it can switch modes after boot, query EDID, save/restore VBE state, expose sysfs attributes (`vbe_version`, `vbe_modes`, OEM strings, `nocrtc`), and optionally use PMI/VGA hardware paths for palette/panning/blanking.
- Risks: Task slot management is global and only partly serialized (`seq` is function-static, slot table is mutex-protected but request sequencing is not obviously fully concurrency-safe); timeouts return boolean-style failure from `wait_for_completion_timeout()` rather than a richer errno; helper path updates via sysfs store raw input into `v86d_path`; many flows depend on userspace helper correctness and timely replies.
- Study notes: The main control path is `uvesafb_probe()` -> `uvesafb_vbe_init()` -> `uvesafb_vbe_init_mode()` -> `uvesafb_init_info()` -> `uvesafb_set_par()`. For behavior, study `uvesafb_exec()` first, then `uvesafb_vbe_getinfo/getmodes/getmonspecs`, then fb callbacks (`check_var`, `set_par`, palette, blank, open/release).
