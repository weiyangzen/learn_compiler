# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dev_coredump.c

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dev_coredump.c`
Purpose: produces a formatted devcoredump after GPU failures/resets, including device metadata, firmware versions, IP state, VM fault info, ring contents, and optionally IB contents.

Important symbols/configuration:
- `#ifndef CONFIG_DEV_COREDUMP` provides no-op stubs; real functionality is compiled only with devcoredump enabled.
- `hw_ip_names[]` maps internal HWIP indices to printable names.
- `amdgpu_devcoredump_fw_info()` prints firmware/feature versions across many IPs and VBIOS metadata from the Atom context.
- `amdgpu_devcoredump_format()` performs the heavy formatting work into a `drm_coredump_printer`, with a sizing pass when `buffer == NULL`.
- It records SoC/memory/GDS/HWIP/version info, discovery dump, firmware inventory, ring timed-out details, VM fault info, per-IP `print_ip_state`, ring buffer dumps, VRAM-lost status, and IB contents looked up through PASID/VM mappings.
- `amdgpu_coredump()` captures runtime state, ring snapshots, job PASID/IB metadata, timestamps, and queues deferred formatting work.
- `amdgpu_coredump_init()` / `amdgpu_coredump_fini()` manage the deferred work item lifecycle.

Dependencies:
- Linux devcoredump, generated kernel release, DRM printer helpers, discovery dump, VM lookup/task-info helpers, BO reserve/kmap paths, and job/ring state.

Integration role:
- Converts transient reset-time GPU state into a persistent userspace-readable `/sys/.../devcoredump/data` artifact.
- Decouples capture from formatting by offloading formatting to `system_unbound_wq`.

Risks:
- Formatting can be extremely large; size cap is `256 MiB`, and actual formatting traverses many subsystems.
- Sizing and formatting passes must remain structurally identical or offsets/output size will drift.
- IB content retrieval depends on BO accessibility and VM lookup at format time, not capture time; some post-reset state may be unavailable or stale.
- Global `adev->coredump` is intentionally single-flight; concurrent failures are dropped while work is busy.

Study notes:
- Understand the two-stage model: lightweight capture in `amdgpu_coredump()`, expensive string generation in worker context.
- The file is read-focused; it snapshots pointers/metadata first, then re-queries some live objects during formatting.
