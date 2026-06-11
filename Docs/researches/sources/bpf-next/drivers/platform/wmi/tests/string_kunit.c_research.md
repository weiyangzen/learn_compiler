# Research: sources/bpf-next/drivers/platform/wmi/tests/string_kunit.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/tests/string_kunit.c`
- Purpose: KUnit coverage for UTF-8/WMI string conversion helpers.
- Important symbols: cases cover ASCII, extended Latin characters, surrogate-pair/multi-code-point strings, padded strings, oversized declared length, and invalid UTF-16 surrogate data.
- Integration role: verifies that conversions NUL-terminate, tolerate padding/oversized buffers reasonably, and reject invalid UTF-8 input on reverse conversion.
- Risks surfaced by tests: `wmi_string_to_utf8s()` may ignore padded trailing NULs and oversized extra content after the first NUL; `wmi_string_from_utf8s()` rejects invalid UTF-8 with `-EINVAL`.
- Study notes: these tests document behavior under malformed-but-common firmware strings better than the implementation comments alone.
