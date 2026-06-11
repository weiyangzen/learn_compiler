# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-ioctl.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-ioctl.h`
- Purpose: public prototypes for ioctl-related helpers shared across ivtv modules.
- Important symbols: exported helpers for VBI service conversion, OSD alpha programming, playback speed, standard switching, input/frequency setters, and `ivtv_set_funcs`.
- Dependencies: requires `struct ivtv`, `struct ivtv_stream`, `struct video_device`, and V4L2 format types from included driver headers.
- Integration role: small interface layer tying ioctl code to streams, VBI, and other subsystems.
- Risks: no comments on locking/ownership expectations, so callers must know state rules from implementations.
- Study notes: useful as a map of the ioctl helpers that other ivtv files depend on.
