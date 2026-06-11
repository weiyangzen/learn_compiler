# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/base.json

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/base.json`
- Purpose/key symbols: Same session fixture shape as `base-2.15.json`, but pointing at the CTF1 sample path under `1/succeed/...`.
- Dependencies/integration: Provides a version-specific baseline for live-session listing tests.
- Risks/study notes: The distinction from `base-2.15.json` is only the trace path versioning, implying tests likely reuse the same logical scenario across protocol/data-version variants.
