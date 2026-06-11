# Research: sources/bpf-next/drivers/tee/qcomtee/shm.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/shm.c`
- Purpose: allocates per-invocation inbound/outbound message buffers for QCOMTEE and supplies a dynamic `tee_shm_pool` implementation backed by Qualcomm TZ memory bridge registration.
- Important symbols: `MAX_OUTBOUND_BUFFER_SIZE`=`4 KiB`, `MAX_INBOUND_BUFFER_SIZE`=`4 MiB`, `qcomtee_msg_buffers_alloc()/free()`, `qcomtee_shm_register()/unregister()`, `pool_ops`, `qcomtee_shm_pool_alloc()`.
- Dependencies/integration: uses `tee_shm_alloc_priv_buf()`, `tee_dyn_shm_alloc_helper()`, and Qualcomm-specific `qcom_tzmem_shm_bridge_create/delete()`; buffer sizing depends on QCOMTEE message layout helpers such as `qcomtee_msg_buffer_args()` and alignment helper `qcomtee_msg_offset_align()`.
- Risks/study notes: inbound sizing is bounded but entirely argument-driven, so large IB/OB sets fail with `-EINVAL`; outbound callback buffer is hard-capped at 4 KiB; both buffers are zeroed because QTEE assumes unused bytes are zero.
