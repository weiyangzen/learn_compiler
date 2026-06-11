# Research: sources/bpf-next/drivers/media/radio/si470x/radio-si470x.h

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/radio/si470x/radio-si470x.h`
- Purpose: shared register map, device state, and common prototypes for the Si470x FM receiver driver family.
- Important symbols: `RADIO_REGISTER_NUM`, register indexes (`POWERCFG`, `CHANNEL`, `STATUSRSSI`, etc.), per-bit masks, `FREQ_MUL`, and `struct si470x_device`.
- Dependencies: Linux core APIs, V4L2 device/control/event headers, wait queues, mutexes, completions, and optional USB/I2C members behind `CONFIG_USB_SI470X` / `CONFIG_I2C_SI470X`.
- Integration role: this header is the ABI between bus-specific implementations and common radio/V4L2 logic via function pointers like `get_register`, `set_register`, `fops_open`, and `vidioc_querycap`.
- Risks: register semantics are encoded as raw bitmasks, so bus backends must preserve exact 16-bit packing and register ordering; the mixed USB/I2C layout makes lifetime and conditional compilation easy to get wrong.
- Study notes: `buffer` is explicitly “multiple of three”, hinting at packed RDS data handling elsewhere; `status_rssi_auto_update` suggests backend-specific polling/interrupt behavior differences.
