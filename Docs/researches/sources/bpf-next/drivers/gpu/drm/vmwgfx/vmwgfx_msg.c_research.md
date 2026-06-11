# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg.c`
- Purpose: host backdoor/RPCI messaging layer plus mksGuestStat ioctl plumbing.
- Important symbols: `struct rpc_channel` carries channel id and cookies; `vmw_open_channel()`, `vmw_send_msg()`, `vmw_recv_msg()`, `vmw_close_channel()` implement the RPCI protocol over VMware hypercalls; `vmw_msg_enabled` globally gates backdoor use.
- Messaging behavior: supports normal and high-bandwidth ports, retries around checkpoint (`MESSAGE_STATUS_CPT`), and falls back to 4-byte payload chunks when HB is unavailable or encrypted memory blocks direct access.
- Public integration: `vmw_host_get_guestinfo()`, `vmw_host_printf()`, and `vmw_msg_ioctl()` expose host interaction; the ioctl copies a user string in, optionally copies a reply out, and caps message size at `PAGE_SIZE`.
- mksstat integration: hypervisor PPN add/remove/reset helpers back `vmw_mksstat_*_ioctl`; when `CONFIG_DRM_VMWGFX_MKSSTATS` is enabled, the file also allocates kernel-owned descriptor pages, hashes pids into slots, and registers per-pid kernel counters.
- Dependencies: architecture-specific hypercall wrappers from `vmwgfx_msg_x86.h`/`_arm64.h`, `vmwgfx_mksstat.h`, Linux user-copy/pinning APIs, and `dev_priv` mksstat arrays.
- Risks/study notes: many paths collapse failures to `-EINVAL`, so debugging root cause may require tracing; user-page pinning for mksstat uses `FOLL_LONGTERM`, and cleanup relies on slot atomics matching process group ids.
