# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dev_coredump.h

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dev_coredump.h`
Purpose: public declarations and data structures for AMDGPU devcoredump support.

Important symbols/configuration:
- `AMDGPU_COREDUMP_VERSION` is `"1"` when enabled.
- `struct amdgpu_coredump_ring` stores per-ring `rptr`, `wptr`, ring index, and offset into the flattened ring DWORD dump.
- `struct amdgpu_coredump_ib_info` stores IB GPU address and size.
- `struct amdgpu_coredump_info` is the captured coredump object: device pointer, task info, timestamp, flags, optional timed-out ring, ring snapshots, formatted text cache, PASID, and trailing IB metadata array.

Dependencies:
- Includes `amdgpu.h`; most structs are only meaningful when `CONFIG_DEV_COREDUMP` is enabled.

Integration role:
- Shared schema between capture, formatting, and devcoredump read/free callbacks.

Risks:
- Flexible array member `ibs[] __counted_by(num_ibs)` makes allocation size correctness important at capture time.

Study notes:
- This header cleanly shows what is captured immediately versus reconstructed later.
