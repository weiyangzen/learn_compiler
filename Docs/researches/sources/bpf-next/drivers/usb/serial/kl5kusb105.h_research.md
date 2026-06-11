# Research: sources/bpf-next/drivers/usb/serial/kl5kusb105.h

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/kl5kusb105.h`

- Purpose: constants/header for the KL5KUSB105 driver, defining vendor IDs, baud-rate codes, request IDs, and partial modem-line bit meanings.
- Important symbols/configuration: `kl5kusb105a_sio_b*` baud codes, `kl5kusb105a_dtb_{7,8}`, request IDs `KL5KUSB105A_SIO_SET_DATA`, `..._POLL`, `..._CONFIGURE`, and read on/off values.
- Integration role: all control transfers in `kl5kusb105.c` are parameterized by these constants. The header is effectively the reverse-engineered device command table.
- Risks: `KL5KUSB105A_DSR` and `KL5KUSB105A_CTS` are identical bitmasks, matching the comment that line decoding is unresolved. That uncertainty directly limits `tiocmget()` accuracy.
- Study notes: the header documents the weakest part of the driver: modem-signal semantics were not confidently reverse engineered.
