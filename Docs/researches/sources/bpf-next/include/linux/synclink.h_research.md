# Research: sources/bpf-next/include/linux/synclink.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/synclink.h`
- Purpose: thin kernel wrapper for the SyncLink serial driver UAPI, adding 32-bit compat ioctl structures on 64-bit kernels.
- Important symbols/config: `MGSL_PARAMS32` mirrors `MGSL_PARAMS` with `compat_ulong_t` fields; compat ioctl numbers `MGSL_IOCSPARAMS32` and `MGSL_IOCGPARAMS32` are defined under `CONFIG_COMPAT`.
- Dependencies/integration: depends on `uapi/linux/synclink.h` and compat types; used by the serial driver’s ioctl layer.
- Risks/study notes: compat structure layout is ABI-sensitive; any divergence from native field ordering or widths breaks 32-bit userspace on 64-bit kernels.
