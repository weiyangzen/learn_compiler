# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-out.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-out.c`
VBI output-side queue ops and raw/sliced format ioctls. Streaming is handled by the shared output thread; for sliced VBI output, `vivid_sliced_vbi_out_process()` scans incoming packets and stores WSS/closed-caption state in `vivid_dev` so capture loopback can inject it later, while stop-streaming clears the remembered WSS/CC flags. Dependencies are VB2, output thread helpers, and VBI capture helpers for shared service-line formatting. Study note: only sliced output is semantically decoded here; raw VBI output is timed and queued but not interpreted in this file.
