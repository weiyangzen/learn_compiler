# Research: sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-decoder.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/arm-spe-decoder/arm-spe-decoder.c`
- Purpose/integration: Record-level Arm SPE decoder; consumes packet stream fragments from a caller-supplied `get_trace()` callback and assembles higher-level `arm_spe_record` entries used by perf AUX tracing.
- Important symbols/deps: `arm_spe_calc_ip()` canonicalizes address payloads for instruction/branch/data virtual/data physical packets; `arm_spe_get_next_packet()` loops over padding and advances bytewise on malformed packets; `arm_spe_read_record()` accumulates fields like IPs, latency, context, op flags, events, and data source until a timestamp or end packet seals the record; depends on `arm-spe-pkt-decoder.h`, `auxtrace.h`, `debug.h`.
- Risks/study notes: malformed packets cause one-byte resynchronization and `-EBADMSG`, which is robust but can discard framing aggressively; address fixups embed architecture-specific assumptions about tagged addresses and EL1/EL2 kernel-space sign extension.
