# Research: sources/bpf-next/tools/perf/util/cs-etm.h

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/cs-etm.h`
- Purpose: public/local definitions for CoreSight ETM metadata layout, packet model, exception enums, and feature-gated decoder entrypoints.
- Important symbols/config:
  - Metadata header layout enums: `CS_HEADER_VERSION`, `CS_PMU_TYPE_CPUS`, `CS_ETM_SNAPSHOT`, and `CS_HEADER_CURRENT_VERSION`.
  - Per-architecture metadata block indices for ETMv3, ETMv4, and ETE (`CS_ETM_*`, `CS_ETMV4_*`, `CS_ETE_*`).
  - Packet representation: `struct cs_etm_packet`, `struct cs_etm_packet_queue`, `CS_ETM_PACKET_MAX_BUFFER`.
  - Trace ID constants such as `CORESIGHT_TRACE_ID_VAL_MASK` and `CS_ETM_PER_THREAD_TRACEID`.
  - Exception encodings for ETMv3/ETMv4 and PID-format enum `cs_etm_pid_fmt`.
- Dependencies:
  - Pulls in perf event definitions and Linux bit macros.
  - When `HAVE_CSTRACE_SUPPORT` is enabled, exposes interfaces using OpenCSD `ocsd_ex_level`.
- Integration role: shared contract between the ETM frontend (`cs-etm.c`) and decoder/backend code; also encodes on-disk auxtrace metadata ABI expectations.
- Risks:
  - Enum values are effectively part of the file-format contract; reordering/breakage would corrupt metadata interpretation.
  - `HAS_PARAM()` users depend on these indices and the “append-only” parameter policy described in comments.
- Study notes:
  - The header version comments explain backward compatibility strategy better than the `.c` file.
  - `CS_IS_VALID_TRACE_ID()` documents the legacy-vs-HW_ID packet distinction used during mapping.
