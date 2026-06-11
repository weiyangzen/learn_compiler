# Research: sources/bpf-next/drivers/rtc/rtc-sa1100.h

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sa1100.h`
- Purpose/integration: shared private header defining `struct sa1100_rtc` state and exposing `sa1100_rtc_init()` for the companion driver.
- Key symbols/deps: stores lock, MMIO register pointers (`rcnr`, `rtar`, `rtsr`, `rttr`), IRQ numbers, `rtc_device *`, and `clk *`; depends only on kernel core types.
- Risks/study notes: no abstraction beyond raw pointers, so register layout correctness is entirely determined by probe-time setup in the `.c` file.
