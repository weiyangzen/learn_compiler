# Research: sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-pkt-decoder.h

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-pkt-decoder.h`
- Purpose/integration: Spec-facing constants/macros for Arm SPE packet decoding: packet kinds, header encodings, address/context/counter/event/op bitfields, and parser return codes.
- Important symbols/deps: defines `struct arm_spe_pkt`, `enum arm_spe_pkt_type`, `ARM_SPE_NEED_MORE_BYTES`, `ARM_SPE_BAD_PACKET`, header masks like `SPE_HEADER0_*`, address extractors, event enums, and op-subclass macros used by both packet and record decoders.
- Risks/study notes: this header is effectively the ABI between raw trace bytes and decoder logic; macros such as subclass checks and EVL/ETS reconstruction are dense and deserve cross-checking against the Arm SPE spec when extending support.
