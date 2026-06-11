# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/usb.h

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/usb.h`
- Purpose: USB constants, endpoint enums, vendor request IDs, and helper prototypes.
- Important symbols: firmware name `MT7601U_FIRMWARE`, request IDs `MT_VEND_DEV_MODE`, `MT_VEND_WRITE`, `MT_VEND_MULTI_READ`, endpoint enums `MT_EP_IN_*` and `MT_EP_OUT_*`.
- Integration role: shared contract for `usb.c` and `mcu.c`; `mt7601u_urb_has_error()` centralizes which URB statuses are treated as fatal.
- Risks/study notes: `MT7601U_FIRMWARE_PATHS` depends on `mt7601u_fw_paths` being visible in `mcu.c`; vendor request IDs are firmware/boot ROM ABI.
