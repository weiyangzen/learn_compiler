# Research: sources/bpf-next/sound/drivers/pcmtest.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/pcmtest.c`
Purpose: virtual ALSA PCM driver for testing and fuzzing playback/capture paths, with timer-driven pointer simulation, synthetic capture data, playback-pattern verification, injected delays/errors, and debugfs observability.

Key symbols/config: module params for enablement, fill mode, delays, and callback error injection; runtime iterator `struct pcmtst_buf_iter`; timer callback `timer_timeout()`; fill/check helpers for interleaved and non-interleaved access; debugfs endpoints `pc_test`, `ioctl_test`, and per-channel `fill_pattern*`.

Dependencies: ALSA PCM/card APIs, managed DMA buffers, timers, debugfs, random bytes, platform-device bootstrap.

Integration role: registers a synthetic PCM device with up to 8 playback and 8 capture substreams; simulates hardware pointer movement entirely in software and exposes test results through global debugfs files.

Risks/study notes: pattern buffers and test-result flags are global, not per-substream/card; fixed 5 Hz timer cadence can distort high-rate/small-period behavior, which the file comments already acknowledge; `pattern_read()` reads up to `MAX_PATTERN_LEN` rather than current pattern length, so consumers must consult the companion `_len` files.
