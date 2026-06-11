# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec.h

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec.h`
- Purpose: central type/ops header for the Meson decoder stack.
- Important symbols/config: `struct amvdec_core`, `struct amvdec_session`, `struct amvdec_ops`, `struct amvdec_codec_ops`, `struct amvdec_format`, `enum amvdec_status`, `MAX_CANVAS`.
- Dependencies/integration: exposes the contract between the generic mem2mem core, hardware-block backends (`vdec_ops`), and codec backends (`codec_ops`).
- Risks/study notes: `amvdec_codec_ops` splits backend responsibilities cleanly, but lifetime rules are implicit: codec private state is expected to be allocated internally, stopped via `.stop`, then freed generically by the core.
