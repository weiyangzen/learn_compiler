# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_xmit.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_xmit.h`
- Purpose/role: common transmit framework and buffer/descriptor plumbing. It defines xmit buffers/frames, packet attributes, per-STA queues, submit/wait context, xmit-private state, IV-construction macros (`WEP_IV`, `TKIP_IV`, `AES_IV`), and APIs for frame allocation/coalescing/classification/queueing/threading.
- Risks/study: this is a high-coupling data-plane header; packet attribute correctness feeds directly into descriptor generation in chip-specific code. Buffer ownership, synchronous submit contexts, and sleeping-STA delivery queues are the main study areas before editing.
