# Research: sources/bpf-next/drivers/gpu/drm/drm_ioctl.c

Source group: `group-001633-68509cc446c3`
Grouped report: `Docs/researches/groups/group-001633-68509cc446c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_ioctl.c`
- **Purpose:** Main DRM ioctl dispatcher and core ioctl implementation file. It defines permission checks, core ioctl tables, native marshaling, and several legacy/user-facing core handlers.
- **Important symbols:** Core handlers `drm_getunique()`, `drm_getclient()`, `drm_getcap()`, `drm_setclientcap()`, `drm_setversion()`, `drm_version()`, `drm_set_client_name()`, helper `drm_ioctl_permit()`, dispatch table `drm_ioctls[]`, and entry points `drm_ioctl_kernel()`, `drm_ioctl()`, `drm_ioctl_flags()`. `drm_noop()` and `drm_invalid_op()` preserve deprecated ABI behavior.
- **Dependencies/configuration:** Depends on `drm_auth`, KMS (`drm_crtc.h`), driver feature flags, file/master structures, uaccess, pci helpers, and `drm_internal.h` declarations. Driver-private ioctls are taken from `dev->driver->ioctls` in the `DRM_COMMAND_BASE..END` range.
- **Integration role:** This is the central chokepoint for all DRM ioctl traffic. It validates access rights (`ROOT_ONLY`, `AUTH`, `MASTER`, `RENDER_ALLOW`), copies user payloads into zero-extended kernel buffers, calls either core or driver handlers, and copies results back.
- **Risks:** ABI stability is dominated by historical quirks documented at the top: especially `GET_UNIQUE`/`SET_VERSION` behavior preserved for libdrm expectations. The dispatcher trusts the kernel’s ioctl descriptor sizes over userspace-provided command sizes, which is correct for safety but means handlers must maintain extensible structs carefully. Security-sensitive behavior lives in `drm_ioctl_permit()`, so incorrect flags on ioctl table entries would be high impact.
- **Study notes:** `drm_ioctl()` intentionally zero-fills any tail beyond user input size, enabling backwards-compatible struct extension. `drm_setclientcap()` mutates per-file feature visibility, and several capabilities are gated on prior `atomic` enablement. The ioctl table is the authoritative map of which core operations render nodes may access.
