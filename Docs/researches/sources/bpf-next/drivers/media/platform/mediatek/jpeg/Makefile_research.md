# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/Makefile

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/Makefile`
- Purpose: build composition for the MediaTek JPEG driver.
- Important symbols: main module `mtk_jpeg.o` is linked from `mtk_jpeg_core.o` and `mtk_jpeg_dec_parse.o`; encoder and decoder hardware helpers are separate composite objects `mtk-jpeg-enc-hw.o` and `mtk-jpeg-dec-hw.o`.
- Integration role: keeps control-plane/core code separated from register-level encoder/decoder implementations.
- Study notes: the split suggests `mtk_jpeg_core.c` orchestrates V4L2/m2m/runtime behavior while `*_hw.c` files own low-level register programming.
