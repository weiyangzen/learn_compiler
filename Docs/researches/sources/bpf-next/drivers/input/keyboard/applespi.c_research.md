# Research: sources/bpf-next/drivers/input/keyboard/applespi.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/applespi.c`
- Purpose: SPI transport/input driver for newer MacBook keyboard + touchpad hardware, including ACPI interface switching, keyboard event decoding, multitouch reporting, Caps Lock LED control, and keyboard backlight persistence.
- Important symbols/config: wire formats in `struct message`, `struct spi_packet`, `struct keyboard_protocol`, `struct touchpad_protocol`; driver state in `struct applespi_data`; module params `fnmode`, `fnremap`, `iso_layout`, `touchpad_dimensions`; command queueing via `want_*` flags and `cmd_msg_lock`; ACPI methods `SIEN`/`SIST` and `_GPE`; EFI variable storage for backlight level.
- Dependencies/integration: built on SPI async transfers, ACPI GPE notifications, Linux input/MT/LED frameworks, debugfs, CRC16 helpers, EFI runtime services, and local tracepoints from `applespi_trace.h`; probe registers keyboard immediately, touchpad later via a work item after model-info response.
- Risks: protocol handling is stateful and timing-sensitive; write/read exchanges are serialized and time out after 1s; message reassembly is hard-limited to `MAX_PKTS_PER_MSG == 2`; resume relies on ACPI re-enable plus touchpad re-init; corrupted CRC/path errors clear active flags to avoid deadlock, so failures can silently drop in-flight state.
- Study notes: keyboard translation is layered (`scancode -> fn remap -> ISO swap`); touchpad coordinates are model-table driven with optional module override; debugfs can record observed touchpad extents; `smp_store_release`/`smp_load_acquire` protect async publication of the touchpad input device.
