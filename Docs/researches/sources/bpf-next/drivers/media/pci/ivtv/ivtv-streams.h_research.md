# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-streams.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-streams.h`
- Purpose: public interface for stream setup and run-state control.
- Important symbols: setup/register/cleanup functions plus encode/decode start-stop and passthrough helpers.
- Dependencies: `struct ivtv`, `struct ivtv_stream`.
- Integration role: exported contract used by ioctl/fileops and perhaps other ivtv modules.
- Risks: header exposes operations with significant side effects but no documented locking assumptions.
- Study notes: pairs naturally with `ivtv-streams.c` and is the control-plane surface above IRQ/queue layers.
