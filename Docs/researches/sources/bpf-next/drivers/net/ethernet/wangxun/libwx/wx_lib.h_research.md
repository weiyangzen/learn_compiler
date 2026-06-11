# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_lib.h

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_lib.h`
Purpose: public header for the shared datapath/runtime library in `wx_lib.c`.

Important symbols/configuration:
- Declares exported fast-path, interrupt, resource, stats, feature, ring-resize, and service-task helpers.
- Notably exposes `wx_xmit_frame`, interrupt-scheme setup/teardown, `wx_write_eitr`, `wx_setup_resources`, and feature/stat entry points.

Dependencies:
- Depends on visible netdev, timer, IRQ, and shared driver structures.

Integration role:
- Acts as the reusable common-library API for device-specific drivers to wire netdev ops, interrupt handling, and open/close flows around `libwx`.

Risks:
- Prototype-only header; sequencing and locking expectations live in the implementation.

Study notes:
- Good minimal checklist of what `libwx` provides beyond raw register programming.
