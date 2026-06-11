# Research: sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-pkt-decoder.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-pkt-decoder.c`
- Purpose/integration: Low-level Arm SPE packet parser and formatter; turns raw bytes into typed packets and can stringify them for debugging/dumps.
- Important symbols/deps: `arm_spe_get_packet()` / `arm_spe_do_get_packet()` dispatch on header formats, with helpers for timestamp/events/source/context/op-type/address/counter/alignment; `arm_spe_pkt_desc()` and its subhelpers render human-readable packet descriptions; relies on macros from `arm-spe-pkt-decoder.h` plus endian/unaligned helpers.
- Risks/study notes: parser correctness depends on header-mask constants and packet-length decoding staying aligned with the architecture spec; unknown/invalid packets fall back to raw dump formatting rather than hard failure, which is good for diagnostics but can hide partial decode issues upstream.
