# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-cap.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-cap.c`
VBI capture implementation for both raw and sliced modes. It defines queue setup/prepare/queue/start/stop hooks, raw/sliced format ioctls, `vivid_fill_service_lines()`, and the actual raw/sliced buffer fill functions that use `vivid_vbi_gen`; in loopback mode it overlays captured WSS/closed-caption data from VBI output state, otherwise it synthesizes WSS from current TPG aspect ratio for 625/50 inputs. Dependencies are the shared capture thread, VBI generator, VB2, and current analog-standard state. Main risks are mode sensitivity to current standard/interlace flag and the amount of stateful behavior hidden behind loopback.
