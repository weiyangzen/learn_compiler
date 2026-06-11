# Research: sources/bpf-next/include/trace/events/siox.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/siox.h`
- Purpose: traces SIOX bus payloads moved into and out of per-device windows in the master buffer.
- Important symbols/configuration: `siox_set_data` dumps inbound bytes copied from `smaster->buf + bufoffset` using `sdevice->inbytes`; `siox_get_data` does the analogous outbound/status dump using `outbytes` and `status_clean`.
- Dependencies/integration/risk/study notes: depends on `siox_master`/`siox_device` definitions not shown here and uses dynamic arrays sized directly from device byte counts. Risk is mostly around buffer offset/length correctness because the trace copies raw device payloads verbatim.
