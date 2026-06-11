# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mcu.c

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mcu.c`
- Purpose: owns MT7601U MCU transport, firmware upload, and higher-level in-band commands used by PHY/init code.
- Important symbols: `mt7601u_mcu_msg_send()` serializes command submission with `dev->mcu.mutex`, assigns 4-bit sequence IDs for reply-bearing commands, wraps packets with `mt7601u_dma_skb_wrap_cmd()`, and optionally waits in `mt7601u_mcu_wait_resp()`. `mt7601u_mcu_function_select()` and `mt7601u_mcu_calibrate()` are the main generic command builders.
- Firmware path: `mt7601u_load_firmware()` validates `struct mt76_fw_header`, programs USB/FCE/PBF registers, and calls `mt7601u_upload_firmware()`, which splits ILM/DLM into `MCU_FW_URB_MAX_PAYLOAD` chunks via `mt7601u_dma_fw()` and waits for `firmware_running()` on `MT_MCU_COM_REG0`.
- Dependencies/integration: depends on USB helpers from `usb.c`, DMA wrapping from `dma.h`, register accessors from `usb.c`/`mt7601u.h`, and tracepoints from `trace.h`. PHY code uses this file for bandwidth/TSSI/calibration operations.
- Risks: response matching only checks seq/event type, so unexpected firmware responses can produce retries/timeouts; recursive chunking in `mt7601u_write_reg_pairs()` and `mt7601u_burst_write_regs()` is simple but stack-recursive; firmware validity checks are size-based only, with no stronger integrity verification.
