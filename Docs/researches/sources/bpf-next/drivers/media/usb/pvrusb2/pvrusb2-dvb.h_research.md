# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-dvb.h

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-dvb.h`
**Purpose:** Shared DVB adapter structures and attach-callback contracts for pvrusb2. **Key symbols/config:** `struct pvr2_dvb_adapter`, `struct pvr2_dvb_props`, `PVR2_DVB_BUFFER_COUNT`, `PVR2_DVB_BUFFER_SIZE`. **Deps/integration:** used by `pvrusb2-dvb.c` and device descriptor code that supplies frontend/tuner attachment callbacks. **Risks:** buffer sizing and frontend array layout are fixed here, so interface changes would ripple broadly. **Study notes:** the header shows that pvrusb2 can support dual frontends (`fe[2]`).
