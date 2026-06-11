# Research: sources/bpf-next/drivers/media/radio/radio-shark2.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-shark2.c`
- Purpose: USB driver for Griffin radioSHARK2, built on the reusable `radio_tea5777` helper rather than the TEA575x path used by the older device.
- Key symbols/config: `shark_write_reg()`/`shark_read_reg()` implement TEA5777 register transport over USB, `debug` module param enables `v4l2_dbg()`, LED support is simpler than radioSHARK1, and `tea.write_before_read = true` models a device quirk.
- Dependencies/integration: uses `radio-tea5777.h`, USB interrupt pipes, V4L2, and optional LED class support.
- Risks/study notes: board logic is thin because most radio behavior lives in `radio-tea5777.c`; resume path only reapplies frequency and LED state, so any other volatile chip state must be reconstructed by the helper.
