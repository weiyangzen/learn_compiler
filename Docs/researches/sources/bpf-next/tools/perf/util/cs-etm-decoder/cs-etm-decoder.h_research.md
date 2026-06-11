# Research: sources/bpf-next/tools/perf/util/cs-etm-decoder/cs-etm-decoder.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cs-etm-decoder/cs-etm-decoder.h`
- Purpose: public interface and trace-parameter structs for the ETM decoder wrapper.
- Important symbols/config: protocol enums (`CS_ETM_PROTO_*`), operation enum (`PRINT` vs `DECODE`), per-protocol register bundles, `struct cs_etm_decoder_params`, and public decoder APIs.
- Dependencies: OpenCSD type headers and Linux integer types.
- Integration role: caller-facing ABI for constructing decoders from auxtrace metadata and feeding trace blocks into them.
- Risks: correct register population is protocol-specific; wrong `operation` or `formatted/fsyncs/hsyncs/frame_aligned` flags will misconfigure OpenCSD.
- Study notes: `cs_etm_mem_cb_type` is the bridge for memory reads during decode, and its signature includes trace channel ID and memory-space information, which matters for correct instruction fetch emulation.
