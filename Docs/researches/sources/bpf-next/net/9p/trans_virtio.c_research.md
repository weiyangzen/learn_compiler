# Research: sources/bpf-next/net/9p/trans_virtio.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/9p/trans_virtio.c`
Purpose: default 9P transport for virtio environments, using a single virtqueue and optional zero-copy page-pinned data paths.

Important symbols/configuration:
- `struct virtio_chan` holds channel ownership (`inuse`), virtqueue state, wait queue, SG array, mount `tag`, and per-channel pinned-page limit.
- `req_done` drains completed virtqueue buffers and completes requests via `p9_client_cb`.
- `p9_virtio_request` issues normal copied requests using scatterlists built from `req->tc` and `req->rc`.
- `p9_virtio_zc_request` supports zero-copy payloads by mapping pages from `iov_iter` into SG entries; static header remains in `req->rc.sdata`.
- `p9_get_mapped_pages`, `pack_sg_list`, `pack_sg_list_p`, and `handle_rerror` are the core data-shaping helpers.
- Device/transport discovery is by virtio mount tag (`VIRTIO_9P_MOUNT_TAG`) exposed via sysfs attribute `mount_tag`.
- Transport module is marked `.def = true`.

Dependencies/integration:
- Depends on virtio core plus `virtio_9p.h`.
- Uses `trans_common.h` and 9P client APIs.
- Registers both a `virtio_driver` and a `p9_trans_module`; runtime matching happens by mount source name against `chan->tag`.

Risks:
- `WRITE_ONCE(req->status, REQ_STATUS_SENT)` happens before queue submission completes; this is deliberate but means error cleanup must drop refs carefully.
- Zero-copy path heavily depends on correct pinned-page accounting through global `vp_pinned`; leaks or mismatched decrements would stall future requests.
- `handle_rerror` only reconstructs error payloads into static buffers and explicitly truncates long replies.
- `p9_virtio_remove` busy-waits for `chan->inuse` to clear and emits emergency logs after 10 seconds; teardown under wedged users can hang long.
- Scatterlist packing assumes request size/page calculations stay under `VIRTQUEUE_NUM`; BUG_ONs enforce invariants.

Study notes:
- This is the most feature-rich 9P transport here and the main reference for zero-copy integration with the 9P request model.
- Compare normal vs ZC request paths to understand how protocol headers stay copied while bulk data bypasses staging buffers.
