# Research: sources/bpf-next/drivers/usb/class/cdc-acm.h

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/class/cdc-acm.h`
Purpose: private header for the CDC ACM driver’s state, limits, and quirk definitions.

Important symbols/configuration:
- Device numbering: `ACM_TTY_MAJOR`, `ACM_TTY_MINORS`, `ACM_MINOR_INVALID`.
- Buffer counts: `ACM_NW`, `ACM_NR`.
- Core structs: `acm_wb`, `acm_rb`, `acm`.
- Bit indices in `acm.flags`: `EVENT_TTY_WAKEUP`, `EVENT_RX_STALL`, `ACM_THROTTLED`, `ACM_ERROR_DELAY`.
- Quirk flags: `NO_UNION_NORMAL`, `SINGLE_RX_URB`, `NO_CAP_LINE`, `IGNORE_DEVICE`, `QUIRK_CONTROL_LINE_STATE`, `CLEAR_HALT_CONDITIONS`, `SEND_ZERO_PACKET`, `DISABLE_ECHO`, `MISSING_CAP_BRK`, `NO_UNION_12`.

Dependencies/integration:
- Consumed only by `cdc-acm.c`.
- Embeds USB, tty, PM, line-coding, waitqueue, and workqueue state in one driver object.

Risks:
- The quirk bit namespace is central to probe/runtime behavior; adding bits requires careful coordination with `acm_ids`.
- `read_urbs[ACM_NR]` is fixed-size while runtime use is bounded by `rx_buflimit`.

Study notes:
- This header is the behavioral map for `cdc-acm.c`; reading it first makes the large `.c` file easier to navigate.
