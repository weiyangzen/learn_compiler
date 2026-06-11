# Research: sources/bpf-next/drivers/staging/media/av7110/av7110_ipack.c

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/av7110/av7110_ipack.c`
Implements PES “instant repack” state handling in `struct ipack`: `av7110_ipack_instant_repack()` parses PES headers incrementally, `write_ipack()` fills/re-flushes the output buffer, and `send_ipack()` finalizes MPEG-1/2 packets and optionally rewrites AC3 substream metadata via `dvb_filter_get_ac3info()`. It depends on `dvb_filter.h`, vmalloc/vfree, and a caller-supplied callback `func(buf,size,priv)`; its integration role is packet normalization/reframing before handing data onward. Study the `found/plength/mpeg/which/done` state machine carefully; risks are recursive refill/reparse paths, heavy reliance on caller-provided buffer size, and subtle AC3 offset/frame count arithmetic.
