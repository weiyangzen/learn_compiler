# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-gen.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vbi-gen.c`
Low-level VBI signal generator. It can convert sliced WSS, Teletext, and closed-caption packets into raw greyscale line samples (`vivid_vbi_gen_raw()`), and it can synthesize the logical sliced packets themselves (`vivid_vbi_gen_sliced()`), including canned CC text, Teletext rows, WSS aspect bits, and a time-of-day packet with parity/Hamming encoding. Dependencies are bit/parity helpers, time/date helpers, and V4L2 sliced-VBI structs. Study note: this file contains the actual on-wire encoding logic and timing assumptions, so it is the main place to study if a compliance test cares about raw VBI waveform content.
