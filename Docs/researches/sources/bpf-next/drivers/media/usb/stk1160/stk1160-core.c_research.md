# Research: sources/bpf-next/drivers/media/usb/stk1160/stk1160-core.c

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-core.c`
- Purpose: USB probe/disconnect logic and foundational register access for the STK1160 driver.
- Important symbols: module param `input`; device ID table `{0x05e1,0x0408}`; `stk1160_read_reg()` / `stk1160_write_reg()` vendor-control helpers; `stk1160_select_input()`; `stk1160_reg_reset()` register script; `stk1160_scan_usb()` bandwidth/endpoint survey.
- Integration role: `stk1160_probe()` rejects USB audio-class interfaces, scans alternate settings for isochronous video bandwidth, allocates `struct stk1160`, initializes vb2/V4L2/I2C, attaches an SAA7115-family subdevice, resets hardware, selects default input, runs AC97 setup, and finally registers the V4L2 node.
- Dependencies: USB control transfers, V4L2 core, vb2, custom I2C bridge, SAA7115 subdevice API, and helpers exported by other STK1160 compilation units.
- Risks: `stk1160_read_reg()` allocates a byte buffer per register read, which is inefficient on hot paths. Probe/teardown correctness depends on deferred `v4l2_device.release = stk1160_release`; disconnect explicitly nulls `dev->udev` so in-flight operations must treat that as the hardware-gone signal.
- Study notes: `stk1160_scan_usb()` computes effective high-speed packet sizes with `hb_mult()`, which is essential for understanding alternate-setting selection and later isochronous allocation behavior.
