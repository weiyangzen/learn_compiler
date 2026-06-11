# Research: sources/bpf-next/include/sound/wavefront.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/wavefront.h`
Purpose: comprehensive legacy WaveFront synth/patch/sample command and file-format definitions. It defines command opcodes, slot/sample/program limits, WavePatch file structs (`wf_patch`, `wf_program`, `wf_sample`, `wf_alias`, drums, multisamples), control IO structs, FX control requests, and many helper macros; mostly self-contained. Risks/study notes: this is old hardware ABI/file-format territory with packed/bitfield-heavy structs, endianness comments, and unusual channel-selection hacks, so correctness depends on strict adherence to documented binary layout.
