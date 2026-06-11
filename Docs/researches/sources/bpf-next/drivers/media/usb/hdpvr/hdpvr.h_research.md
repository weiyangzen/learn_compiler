# Research: sources/bpf-next/drivers/media/usb/hdpvr/hdpvr.h

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/hdpvr/hdpvr.h`
**Purpose:** Shared declarations for the HD PVR driver: device state, protocol constants, enums, buffer types, and cross-file APIs. **Key symbols/config:** `struct hdpvr_device`, `struct hdpvr_buffer`, `struct hdpvr_options`, status enums, `CTRL_*` request values, firmware version constants, input/audio/bitrate mode enums. **Deps/integration:** included by all `hdpvr-*` translation units; ties together USB control, V4L2 control, streaming, and optional I2C. **Risks:** a large amount of behavior is driven by magic numbers and comments documenting reverse-engineered protocol details. **Study notes:** read this first when mapping fields like `status`, `flags`, `usbc_buf`, and `options` across the driver.
