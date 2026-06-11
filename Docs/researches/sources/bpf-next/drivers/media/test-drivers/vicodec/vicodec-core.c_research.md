# Research: sources/bpf-next/drivers/media/test-drivers/vicodec/vicodec-core.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vicodec/vicodec-core.c`
- Purpose: full virtual mem2mem codec device; registers three video nodes (`stateful-encoder`, `stateful-decoder`, `stateless-decoder`) and drives FWHT encode/decode over vb2 buffers.
- Key symbols: `struct vicodec_ctx`, `struct vicodec_q_data`, `device_process()`, `job_ready()`, `device_run()`, format ioctls, vb2 ops, request validation, streaming setup/teardown, `register_instance()`, `vicodec_probe()`.
- Integration/risk/study notes: deeply tied to V4L2 mem2mem, vb2-vmalloc, control framework, media requests, and FWHT helpers; stateful decoder has bytestream scanning/resolution-change handling via `get_next_header()` and `SOURCE_CHANGE` events, while stateless decode requires request-supplied FWHT params; study the queue/state machine carefully because header scanning, partial-frame assembly, ref-frame management, and dynamic-resolution restarts are the highest-risk areas.
