# Research: sources/bpf-next/drivers/usb/typec/ucsi/ucsi_stm32g0.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_stm32g0.c`
- Purpose: I2C UCSI driver for STM32G0 Type-C/PD controllers, with optional asynchronous firmware update and STM32 bootloader support.
- Important symbols: `struct ucsi_stm32g0` tracks runtime I2C client, optional bootloader client at fixed address `0x51`, bootloader mode, firmware name, suspend state, and UCSI handle; `ucsi_stm32g0_bl_*()` implements STM32 AN4221 bootloader protocol; `ucsi_stm32g0_fw_cb()` performs flash/update flow.
- Dependencies: Linux I2C core, firmware loader (`request_firmware_nowait`), interrupt subsystem, UCSI core, STM32 bootloader protocol details, device property `"firmware-name"`.
- Integration role: probe first creates the UCSI object, detects whether normal firmware or bootloader is responding, optionally registers live UCSI immediately, and if firmware updating is enabled, asynchronously reflashes or updates firmware without stalling boot.
- Risks: firmware flashing tears down and re-registers IRQ/UCSI mid-flight; bootloader detection is speculative and depends on read failures at normal UCSI address; global mass erase and option-byte writes are destructive if mis-targeted; suspend/resume only applies outside bootloader mode.
- Study notes: bootloader transport uses explicit XOR/checksum framing and ACK/NACK/BUSY status bytes; IRQ handler reads CCI directly and sets `wakeup_event` while suspended, then resume synthesizes a PM wakeup after `synchronize_irq()`.
