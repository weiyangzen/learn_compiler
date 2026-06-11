# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-core.c

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-core.c`
- Main V4L2 mem2mem encoder driver for Allegro/Xilinx VCU hardware. It covers probe/remove, runtime PM, firmware loading, MCU register control, SRAM mailbox transport, channel lifecycle, VB2/V4L2 IOCTLs, and SPS/PPS/VPS injection.
- Important state types are `struct allegro_dev` for device-global resources, `struct allegro_channel` for one encoder instance, `struct allegro_mbox` for SRAM ring mailboxes, and `struct fw_info` for firmware-layout differences.
- Firmware integration is central: `supported_firmware[]` keys off MCU/codec firmware sizes, then drives mailbox offsets, mailbox protocol version, and suballocator size. `allegro_fw_callback()` resets the MCU, copies firmwares, initializes mailboxes, allocates suballocator memory, and registers the mem2mem video device.
- Encoding path: `allegro_device_run()` pulls one dst buffer and one src buffer, pushes them to firmware with opaque handles, and later `allegro_handle_encode_frame()` finishes them after parsing firmware metadata. The driver prepends H.264/HEVC parameter sets and filler into reserved headroom (`ENCODER_STREAM_OFFSET`) in capture buffers.
- V4L2 integration is broad: queue ops, format negotiation, frame interval control, encoder start/stop commands, event subscription, and a large control set for profiles, levels, QP, bitrate mode, CPB size, GOP size, and a custom encoder-buffer control.
- Hardware dependencies are explicit: regmap-backed `regs` and `sram` resources, `xlnx,vcu-settings` syscon, `core_clk`/`mcu_clk`, threaded IRQs, runtime PM, DMA-coherent buffers, and mailbox-triggered MCU commands.
- Risks visible in this file:
  - `allegro_mcu_send_create_channel()` calls `allegro_alloc_buffer()` without checking its return value before using `blob->vaddr`.
  - `v4l2_cpb_size_to_mcu()` divides by `bitrate / 1000`; bitrate controls are created with minimum `0`, so a zero bitrate can make this unsafe.
  - `allegro_mbox_write()` advances the tail without checking free space against the head; correctness depends on firmware/protocol never overfilling the ring.
  - Firmware compatibility is inferred from firmware byte sizes, which is brittle if packaging changes without size stability.
- Study note: this driver is easiest to read in layers: MCU transport, channel/config encoding, buffer lifecycle, then V4L2 control/IOCTL surface.
