# Research: sources/bpf-next/include/soc/bcm2835/raspberrypi-firmware.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/bcm2835/raspberrypi-firmware.h`
Public interface to Raspberry Pi mailbox/property firmware services. It defines property status values, property tag header ABI, a large enum of firmware tags, clock IDs, `struct rpi_firmware_clk_rate_request`, and conditionally available APIs like `rpi_firmware_property()` and `rpi_firmware_get()` with stubs when disabled.

Dependencies include DT and Linux type headers. Integration role is the firmware RPC boundary used by drivers needing clocks, power, framebuffer, GPIO, OTP, or reboot/display notifications. Risks are strict little-endian packed payload formatting, large tag-space maintenance, and feature absence when `CONFIG_RASPBERRYPI_FIRMWARE` is off. Study note: the stub behavior is intentional API design; callers must handle `-ENOSYS` and `NULL`.
