# Research: sources/bpf-next/sound/usb/fcp.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/fcp.c`
- Purpose: vendor-specific Focusrite Control Protocol driver exposing a hwdep control channel plus an ALSA “Level Meter” control, while leaving most device logic to user space.
- Important symbols/configuration: `struct fcp_data` stores protocol/session state, notification URB config, and meter control state; `fcp_usb()` implements request/ACK/response exchange with validation; ioctl handlers support init, arbitrary command pass-through, meter map, and meter labels; hwdep ops provide privileged open, ioctl, read, poll, release; `fcp_notify()` services interrupt notifications and command ACKs.
- Dependencies/integration: uses ALSA hwdep/control/mixer infrastructure, `uapi/sound/fcp.h` ABI, `usb_mixer_interface` ownership, and local mixer helpers; notification URB is attached to the mixer object and reinitialized on suspend/reconnect.
- Risks/study notes: kernel intentionally exposes raw-ish command access gated only by `CAP_SYS_RAWIO`; command filter blocks writes to flash segment 0 but otherwise trusts user-space protocol handling; meter-label TLV/state changes mutate control metadata dynamically, so tracing ctl notifications is important.
