# Research: sources/bpf-next/include/sound/emux_legacy.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/emux_legacy.h`
- Purpose: OSS-compatibility constants for EMUX/EMU8000-style synth control and effect programming.
- Important symbols/configuration: `_EMUX_OSS_*` ioctl/control IDs; mode enum `EMUX_MD_*`; effect enum `EMUX_FX_*`; `EMUX_NUM_EFFECTS`; effect flag values `EMUX_FX_FLAG_OFF/SET/ADD`.
- Dependencies: includes `sound/seq_oss_legacy.h`.
- Integration role: compatibility layer between modern EMUX internals and older OSS synth control semantics.
- Risks: these numeric IDs are legacy ABI and effectively frozen. The effect index ordering must stay in sync with raw-effect tables elsewhere.
- Study notes: this is semantic metadata, not hardware access; most of its value is in mapping old userspace concepts to internal control slots.
