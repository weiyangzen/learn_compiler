# Research: sources/bpf-next/drivers/rtc/rtc-ssd202d.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ssd202d.c`
- Purpose/integration: SigmaStar/MStar SSD202D RTC driver for an unusual isolated register interface where reads/writes require `iso_en` gating sequences.
- Key symbols/deps: `ssd202d_rtc_isoctrl()` emits a fixed handshake sequence and polls ack bits, `ssd202d_rtc_read_reg()/write_reg()` shuttle data through `RDDATA/WRDATA`, and time is modeled as `base + counter`; depends on MMIO, polling helpers, RTC core.
- Risks/study notes: all correctness hinges on the handshake sequence and timing assumptions; helper functions ignore return status from `ssd202d_rtc_isoctrl()`, so failures do not propagate cleanly.
