# Research: sources/bpf-next/sound/core/timer_compat.c

Source group: `group-004212-5d999dc399c4`
Grouped report: `Docs/researches/groups/group-004212-5d999dc399c4_research.md`

## `sources/bpf-next/sound/core/timer_compat.c`
Purpose: 32-bit compat ioctl wrapper for the ALSA timer userspace API.

Important symbols/configuration:
- Compat structs `snd_timer_gparams32` and `snd_timer_info32`; `gparams32` is `__packed` to stabilize 32-bit layout/alignment.
- Compat helpers: `snd_timer_user_gparams_compat`, `snd_timer_user_info_compat`.
- Compat dispatcher: `__snd_timer_user_ioctl_compat`, wrapped by `snd_timer_user_ioctl_compat` under `tu->ioctl_lock`.

Dependencies/integration:
- Included directly from `timer.c`, not built as a standalone TU.
- Reuses `timer_set_gparams`, `snd_timer_user_status32/64`, and `__snd_timer_user_ioctl`.

Integration role:
- Preserves 32-bit userspace ABI on 64-bit kernels by translating a small set of layout-sensitive ioctls while forwarding layout-compatible ones.

Risks:
- `snd_timer_user_info_compat()` copies `t->hw.resolution` directly, unlike mainline info paths that may call `snd_timer_hw_resolution()`, so dynamic-resolution devices can expose different values here.
- Compat correctness depends on shared constants using the same ioctl numbers with different struct layouts.

Study notes:
- Compare which ioctls are forwarded unchanged versus translated; the translated ones are exactly the layout-sensitive cases.
- This file is tightly coupled to private types from `timer.c`, especially `snd_timer_user` and status structs.
