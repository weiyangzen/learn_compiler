# Research: sources/bpf-next/sound/soc/uniphier/aio-compress.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/uniphier/aio-compress.c`
Compressed-audio path for UniPhier AIO, limited to IEC61937/SPDIF-style streams. It allocates a 33-bit DMA-capable ring buffer in `uniphier_aio_comprdma_new()`, validates codec/profile in `set_params`, configures AIO DMA/port/interface blocks in `prepare`, handles start/stop via `aiodma_ch_set_enable()`, and copies user data into hardware format in `aio_compr_send_to_hw()` by splitting 32-bit IEC words into two 16-bit frames and tracking dynamic `Pc` stream type. Dependencies are the common AIO helpers in `aio.h`/`aio-core.c`, DMA mapping, ALSA compressed offload APIs, and IEC61937 constants. Risks: output path doubles buffer consumption and manual header parsing is subtle; `copy()` mixes DMA sync, ring accounting, and user access; only IEC61937/SPDIF profile is accepted. Study notes: `sub->use_mmap = false` distinguishes compressed from PCM mode, and `pointer()` reports copied totals differently for output because of the 2x frame expansion.
