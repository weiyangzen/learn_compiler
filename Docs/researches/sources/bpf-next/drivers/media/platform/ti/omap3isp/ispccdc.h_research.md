# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccdc.h

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccdc.h`
Purpose: public definitions for the CCDC module’s state, constants, and exported functions.

Important symbols/configuration:
- Input/output routing enums and flags: `CCDC_INPUT_*`, `CCDC_OUTPUT_*`.
- LSC and stop-state machines: `enum ispccdc_lsc_state`, `CCDC_STOP_*`, and event bits `CCDC_EVENT_*`.
- Pad numbering: `CCDC_PAD_SINK`, `CCDC_PAD_SOURCE_OF`, `CCDC_PAD_SOURCE_VP`.
- `struct isp_ccdc_device` stores active formats/crop, output video node, control state, FPC/LSC resources, underrun/stream state, and locking primitives.

Dependencies/integration:
- Includes userspace API definitions from `<linux/omap3isp.h>`, workqueue support, and `ispvideo.h`.
- Exported functions cover init/cleanup, entity registration, busy/ISR handling, context restore, and max-rate calculation.

Risks:
- `struct isp_ccdc_device` includes state touched from ioctl context, IRQ context, and workqueue context; reading the struct layout is necessary to follow synchronization.
- The bitfield-heavy stop-state definitions are compact but easy to misuse if extended.

Study notes:
- This header is the quickest way to understand which parts of `ispccdc.c` are intended to be externally callable versus purely internal.
