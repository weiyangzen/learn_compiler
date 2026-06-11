# Research: sources/bpf-next/sound/soc/intel/avs/cldma.h

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/cldma.h`
Purpose: public CLDMA interface for the AVS loader path. Important symbols are `AVS_CL_DEFAULT_BUFFER_SIZE`, the `code_loader` extern, and lifecycle APIs `init/setup/set_data/transfer/interrupt/free`. Integration role: lets loader and platform code call into the CLDMA transport without exposing struct internals here. Risks/study notes: `struct hda_cldma` is opaque in the header, so consumers must rely on the single exported global instance pattern shown in `cldma.c`.
