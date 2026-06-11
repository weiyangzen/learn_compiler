# Research: sources/bpf-next/drivers/platform/wmi/tests/marshalling_kunit.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/tests/marshalling_kunit.c`
- Purpose: parameterized KUnit coverage for `wmi_unmarshal_acpi_object()` and `wmi_marshal_string()`.
- Important symbols: fixtures for integer/string/buffer/package encodings, invalid ACPI objects (nested package, reference, processor, power resource), and malformed WMI strings (empty, oversized, undersized, non-ASCII).
- Integration role: executable spec for packed-buffer layout, alignment guarantees, minimum-size rejection, and string ASCII validation.
- Risks surfaced by tests: nested packages are intentionally unsupported; minimum-size checks return failure even when object conversion would otherwise succeed; malformed WMI string lengths are rejected.
- Study notes: the expected byte arrays are the clearest reference for ABI-relevant packing rules in `marshalling.c`.
