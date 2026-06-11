# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_ts.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_ts.c`
- Purpose: provides low-level MPEG-TS packet helpers reused by PSI and likely PES writers: PCR bit packing, continuity-counter increment, null-packet generation, and PCR-only packet generation with adaptation fields.
- Risks/study notes: `vidtv_ts_pcr_write_into()` intentionally does not increment CC, matching the code comment for adaptation-only PCR packets; both write helpers sanity-check the final size against `TS_PACKET_LEN`, so callers depend on `vidtv_memcpy`/`vidtv_memset` honoring bounds exactly.
