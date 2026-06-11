# Research: sources/bpf-next/drivers/media/radio/radio-tea5777.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-tea5777.c`
- Purpose: reusable V4L2/helper implementation for TEA5777 AM/FM tuner chips; board drivers only provide low-level register read/write ops.
- Key symbols/config: `radio_tea5777_set_freq()` converts V4L2 frequency units into FM/AM PLL fields, `radio_tea5777_update_read_reg()` handles deferred reads and `write_before_read` quirks, `vidioc_s_hw_freq_seek()` implements bounded hardware seek, and `radio_tea5777_init()/exit()` own the `video_device`.
- Dependencies/integration: depends on `radio-tea5777.h`, V4L2 fh/ioctl/control APIs, and board-supplied `struct radio_tea5777_ops`.
- Risks/study notes: seek support rejects `wrap_around`; readback cache invalidation (`tea->read_reg = -1`) is central to understanding status freshness; naming still uses some `tea575x_*` identifiers even though this is TEA5777 code.
