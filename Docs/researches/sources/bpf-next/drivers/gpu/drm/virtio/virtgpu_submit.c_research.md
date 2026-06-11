# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_submit.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_submit.c`
- Purpose: virgl execbuffer submission path with explicit fence-fd handling, syncobj dependencies, ring selection, and post-submit syncobj signaling.
- Important symbols: `struct virtio_gpu_submit`, `virtio_gpu_parse_deps()`, `virtio_gpu_parse_post_deps()`, `virtio_gpu_fence_event_create()`, `virtio_gpu_init_submit()`, `virtio_gpu_execbuffer_ioctl()`.
- Dependencies/integration: consumes `virtio_gpu_fpriv` ring/context state, waits on incoming fences unless same-context, locks GEM reservations, submits via `virtio_gpu_cmd_submit()`, and exports completion through sync file, syncobjs, or DRM event.
- Risks/study notes: this is the densest userspace ABI path in the subset. Ordering is deliberate: parse deps, wait on external fences, lock buflist, submit, then install out-fence/syncobj state. Ring-context filtering avoids self-deadlock on same-context dependencies.
