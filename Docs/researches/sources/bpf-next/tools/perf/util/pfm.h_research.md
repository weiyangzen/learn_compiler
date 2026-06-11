# Research: sources/bpf-next/tools/perf/util/pfm.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/pfm.h`
- Purpose: public libpfm integration interface with compile-time stubs.
- Important symbols: `parse_libpfm_events_option`, `print_libpfm_events`.
- Dependencies/integration: feature-gated on `HAVE_LIBPFM`; without it, parsing becomes a no-op success and listing prints nothing.
- Risks/study notes: stubbed success for `parse_libpfm_events_option` can hide missing libpfm support unless callers separately gate UX/messages.
