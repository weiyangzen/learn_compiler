# Research: sources/bpf-next/drivers/hwmon/corsair-cpro.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/corsair-cpro.c`
- Purpose: HID hwmon driver for Corsair Commander Pro / 1000D fan controller, exposing temperatures, fan RPM, PWM, rail voltages, writable PWM and fan target, plus firmware/bootloader debugfs files.
- Important symbols/config: command opcodes `CTL_GET_*` / `CTL_SET_*`, `send_usb_cmd()` for synchronous HID transactions using a completion and shared buffers, bitmaps for connected temp/fan ports, and cached `target[]` because device fan-target readback is unknown.
- Integration/risk/study notes: integrates with HID raw events while intentionally keeping `HID_CONNECT_HIDRAW` enabled; hwmon visibility is connection-dependent. Risks are protocol races with simultaneous hidraw userspace, reliance on exact report sizes (`IN_BUFFER_SIZE`), and software-only tracking for `fan_target` state.
