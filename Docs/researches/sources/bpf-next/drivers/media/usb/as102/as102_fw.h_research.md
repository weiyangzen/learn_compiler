# Research: sources/bpf-next/drivers/media/usb/as102/as102_fw.h

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as102_fw.h`
- Purpose: firmware packet format definitions and firmware uploader declaration.
- Important symbols: `MAX_FW_PKT_SIZE`, `struct as10x_raw_fw_pkt`, and `struct as10x_fw_pkt_t`, both `__packed` to match wire layout.
- Dependencies/integration: shared by firmware upload code and USB packet transport. Exposes `as102_fw_upload()` to kernel-side callers.
- Risks/study notes: packed layout is ABI-relevant; changing it breaks firmware download framing immediately.
