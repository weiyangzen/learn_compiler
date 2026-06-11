# Research: sources/bpf-next/drivers/gpu/drm/drm_ioc32.c

Source group: `group-001633-68509cc446c3`
Grouped report: `Docs/researches/groups/group-001633-68509cc446c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_ioc32.c`
- **Purpose:** 32-bit userspace compatibility layer for selected DRM ioctls on 64-bit kernels, translating compat struct layouts into native core ioctl calls.
- **Important symbols:** Compat struct definitions such as `drm_version32_t`, `drm_unique32_t`, `drm_client32_t`, `drm_wait_vblank32_t`, and x86-only `drm_mode_fb_cmd232_t`. Dispatchers include `compat_drm_version()`, `compat_drm_getunique()`, `compat_drm_getclient()`, `compat_drm_wait_vblank()`, `compat_drm_mode_addfb2()`, and table `drm_compat_ioctls[]`.
- **Dependencies/configuration:** Uses `linux/compat.h`, `copy_from_user/copy_to_user`, `compat_ptr()`, `drm_ioctl_kernel()`, core ioctl handlers from `drm_ioctl.c`, and `array_index_nospec()` for hardened indexing. Some handlers exist only on `CONFIG_X86`.
- **Integration role:** `drm_compat_ioctl()` sits in the file-ops compat path and either routes to a dedicated translation routine or falls back to native `drm_ioctl()` for ioctls assumed layout-compatible.
- **Risks:** The fallback assumption for ioctls without explicit compat handlers is intentionally permissive and can hide ABI mismatches in driver-private or newly added commands. Several legacy ioctls are stubbed as defunct (`SET_UNIQUE` returns `-EINVAL`, `GET_STATS` clears output, `UPDATE_DRAW` no-ops), preserving compatibility quirks rather than behavior.
- **Study notes:** `compat_drm_mode_addfb2()` copies the struct in two pieces because the 32-bit packed layout diverges around `modifier[]`. `compat_drm_wait_vblank()` copies reply fields back even if the kernel handler failed, so callers can observe partially updated reply state consistent with native ioctl behavior.
