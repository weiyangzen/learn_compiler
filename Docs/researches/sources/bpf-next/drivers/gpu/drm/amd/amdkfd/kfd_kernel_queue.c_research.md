# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_kernel_queue.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_kernel_queue.c`
- Purpose: allocates, initializes, submits to, and destroys kernel-managed queues such as HIQ.
- Important symbols: `kq_initialize`, `kq_uninitialize`, `kq_acquire_packet_buffer`, `kq_submit_packet`, `kernel_queue_init/uninit`.
- Dependencies: queue setup via `init_queue`, MQD managers from DQM, doorbell allocators, GTT SA memory allocators, PM4 packet constants, and GPU reset/FED checks.
- Integration role: provides the low-level ring buffer and doorbell plumbing KFD uses for internal command submission, especially HIQ management.
- Risks: wraparound logic reserves one dword permanently and fills tail with NOPs, so callers must size packets carefully; `kq_uninitialize` skips HIQ destroy if `down_read_trylock` fails during reset-domain contention, which may leave hardware state to broader reset flows.
- Study notes: write-pointer handling supports 32-bit and 64-bit doorbells; submission aborts on `amdgpu_amdkfd_is_fed`, treating fatal error detect as a hard stop.
