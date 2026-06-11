# Research: sources/bpf-next/tools/perf/util/data-convert-json.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/data-convert-json.c`
- Purpose: exports `perf.data` samples to a JSON document with headers plus a `samples` array.
- Important symbols/config:
  - `struct convert_json` tracks output `FILE *`, first-element formatting, optional time filtering, and counters.
  - Small JSON helpers (`output_json_string`, `output_json_key_*`, etc.) implement manual pretty-printing and escaping.
  - `process_sample_event()` resolves symbols/callchains and writes one sample object.
  - `output_headers()` serializes perf header/environment metadata.
  - `bt_convert__perf2json()` sets up the session, rejects unsupported modes (`--all`, `--tod`), emits top-level JSON, and processes events.
- Dependencies:
  - perf session/tool framework, symbol/thread/map resolution, time-range parsing.
  - Optional libtraceevent for decoding raw tracepoint fields into string values.
- Integration role: lightweight human/interop export path, compared to the richer CTF backend.
- Risks:
  - JSON is streamed directly to `FILE *`; failures during event processing can leave a partially written document.
  - Callchain resolution depends on symbolization succeeding; unresolved frames still emit IPs but lose symbolic context.
  - Raw tracepoint field export is stringified, so type fidelity is lower than in the CTF exporter.
- Study notes:
  - Sample output uses the evlist’s combined sample type rather than only the current event’s sample type.
  - AUX/auxtrace events are processed into session state, but only normal samples are emitted into JSON.
