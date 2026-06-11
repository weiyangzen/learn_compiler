# Research: sources/bpf-next/sound/core/pcm_compat.c

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/pcm_compat.c`
- Purpose: 32-bit compatibility ioctl translation layer for the PCM userspace ABI, included from native PCM ioctl handling.
- Important symbols/configuration: compat struct definitions (`snd_pcm_hw_params32`, `snd_pcm_sw_params32`, `snd_pcm_channel_info32`, `compat_snd_pcm_status64`, transfer structs); compat handlers for delay/rewind/forward/xfer/status/hw/sw params; special handling for x32 ABI and buggy historical sync-ptr layout.
- Dependencies: core PCM ioctl helpers not shown here (`snd_pcm_common_ioctl`, `snd_pcm_status_user32`, `snd_pcm_hw_params`, `recalculate_boundary`, `pcm_lib_apply_appl_ptr`, etc.), plus Linux compat pointer helpers.
- Integration role: preserves ioctl ABI across 32-bit user space on 64-bit kernels. It copies, reshapes, bounds-fixes, and returns PCM state in layouts expected by legacy applications and special ABIs.
- Risks: ABI code is layout-sensitive and difficult to change safely. Boundary recalculation, pointer remapping for vectored I/O, x32 special cases, and the old `sync_ptr` padding bug are all compatibility traps. Errors here break existing binaries rather than source builds.
- Study notes: `snd_pcm_ioctl_compat()` is the dispatch map; `snd_pcm_ioctl_hw_params_compat()` and `snd_pcm_ioctl_sync_ptr_buggy()` are the most ABI-sensitive parts; note that compat mode disables old mmap status/control usage via `pcm_file->no_compat_mmap = 1`.
