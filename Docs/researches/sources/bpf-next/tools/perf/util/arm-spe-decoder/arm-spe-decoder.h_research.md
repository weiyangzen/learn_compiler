# Research: sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-decoder.h

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-decoder.h`
- Purpose/integration: Public API and bit definitions for Arm SPE record decoding, including event masks, decoded operation classes, record/buffer/decoder structs, and constructor/decode entry points.
- Important symbols/deps: exported flags include `ARM_SPE_*` event bits and `enum arm_spe_op_type` / secondary op enums; `struct arm_spe_record` is the canonical decoded output; `struct arm_spe_params` abstracts trace delivery; includes `arm-spe-pkt-decoder.h`.
- Risks/study notes: op taxonomy is a packed bitfield contract shared with decoder logic, so additions must stay synchronized with packet interpretation in `arm-spe-decoder.c`.
