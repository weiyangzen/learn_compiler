# Research: sources/bpf-next/drivers/media/usb/gspca/sunplus.c

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/sunplus.c`
- Purpose: Shared JPEG driver for several Sunplus/SPCA5xx bridges (`SPCA504`, `504B`, `504C`, `533`, `536`) and many branded variants.
- Important symbols: `struct sd` tracks bridge/subtype, autogain flag, and JPEG header; `spca504_*`, `spca504A_*`, `spca504B_*`, and `spca50x_*` helpers implement bridge-specific command/acknowledgement flows; qtables are embedded as static arrays.
- Dependencies/integration: depends on `gspca.h`, `jpeg.h`, and bridge-specific USB vendor commands; `sd_config()` selects mode tables by bridge and subtype, while `sd_start()` creates a JPEG header and drives the right start sequence.
- Risks: dense subtype branching, many magic register writes, partial USB error propagation, and `sd_pkt_scan()` mutates incoming packet data to escape `0xff` bytes before framing JPEG.
- Study notes: autogain is only a stored control until start time on some hardware, not a host feedback algorithm; the packet parser has bridge-specific SOF offsets and treats raw frame payload as JPEG-without-escaping.
