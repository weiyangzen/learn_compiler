# Research: sources/bpf-next/drivers/comedi/drivers/pcmmio.c

Source group: `group-001211-7228363baf41`
Grouped report: `Docs/researches/groups/group-001211-7228363baf41_research.md`

## `sources/bpf-next/drivers/comedi/drivers/pcmmio.c`
Purpose: multifunction PC/104 driver for PCM-MIO with 16-bit AI, 8-channel AO, and two 24-bit DIO banks, one of which supports edge-triggered interrupt commands. Important symbols/config: separate AI/AO serial-style command/status register sets, paged WS16C48 DIO register access (`pcmmio_dio_read/write`), interrupt control (`pcmmio_start_intr`, `pcmmio_handle_dio_intr`, `pcmmio_cmd/cmdtest/cancel`), and synchronous AI/AO insn handlers that account for ADC/DAC command pipelining.

Integration role: combines multiple resource blocks on one board and maps DIO edge interrupts into Comedi async events/samples, while AI/AO remain immediate-mode. Risks/study notes: paged DIO access relies on careful spinlock protection; the prompt shows `PCMMIO_PAGE_MASK` using `PCMUIO_PAGE(3)`, which looks like a typo; DIO interrupt polarity is encoded via nonzero `CR_RANGE` or `CR_AREF`; and AO subdevice flags are `SDF_READABLE` despite implementing writes, which is worth checking against intended semantics.
