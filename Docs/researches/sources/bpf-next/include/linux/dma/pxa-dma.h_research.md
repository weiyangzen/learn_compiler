# Research: sources/bpf-next/include/linux/dma/pxa-dma.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/pxa-dma.h`
Purpose: simple request-parameter definitions for PXA DMA channels.

Important symbols: `enum pxad_chan_prio` and `struct pxad_param` (`drcmr`, `prio`). No other dependencies or helpers.

Integration role: clients request DMA channels with a required requestor line and minimum acceptable priority. Risk is small; the main semantic detail is that granted priority may be higher than requested.

Study notes: this is a pure configuration schema header.
