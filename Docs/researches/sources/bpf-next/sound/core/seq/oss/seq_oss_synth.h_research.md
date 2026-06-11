# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_synth.h

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_synth.h`
- Purpose: public synth-management declarations for the OSS sequencer layer.
- Important symbols: lifecycle/setup/reset/load-patch/ioctl/info helpers and address/sysex conversion routines.
- Integration role: consumed by init, event conversion, ioctl, and RW code.
- Risks: none beyond matching the assumptions in `seq_oss_synth.c`.
- Study notes: this header is the abstraction boundary between OSS emulation and registered synth drivers.
