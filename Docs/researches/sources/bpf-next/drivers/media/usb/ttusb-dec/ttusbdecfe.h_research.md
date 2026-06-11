# Research: sources/bpf-next/drivers/media/usb/ttusb-dec/ttusbdecfe.h

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/ttusb-dec/ttusbdecfe.h`
- Purpose: public internal interface between the DEC USB transport driver and its frontend shim.
- Important symbols: `struct ttusbdecfe_config` with a single `send_command` callback; exported attach prototypes `ttusbdecfe_dvbs_attach()` and `ttusbdecfe_dvbt_attach()`.
- Integration role: keeps frontend logic transport-agnostic by routing all hardware interaction through the callback.
- Study note: this is a narrow API boundary; no transport state leaks into the frontend implementation beyond command submission.
