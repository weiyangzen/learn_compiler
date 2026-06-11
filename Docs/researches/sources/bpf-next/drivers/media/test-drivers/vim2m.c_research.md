# Research: sources/bpf-next/drivers/media/test-drivers/vim2m.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vim2m.c`
- Purpose: full virtual V4L2 mem2mem test driver covering format negotiation, scaling/format conversion/flip processing, request-aware controls, vb2 queueing, and mem2mem scheduling; core symbols are `device_process()`, `copy_two_pixels()`, `job_ready()/device_run()/device_work()`, queue ops, and the `formats[]` table.
- Risks/study notes: it is a framework exerciser more than a hardware model, so “processing time” is simulated by delayed completion after synchronous CPU work; multiplanar mode changes queue types and metadata but processing still operates on plane 0 packed data; supported output/capture formats are intentionally asymmetric, and Bayer handling exists only on capture output paths.
