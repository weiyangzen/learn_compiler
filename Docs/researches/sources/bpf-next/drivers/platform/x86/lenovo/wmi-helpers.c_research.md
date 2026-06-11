# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-helpers.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-helpers.c`
- Purpose: Common helper for Lenovo WMI methods that return integer-like results.
- Important symbols: `lwmi_dev_evaluate_int()`.
- Dependencies/integration: Wraps `wmidev_evaluate_method()` and is imported by `wmi-gamezone.c` and `wmi-other.c`.
- Behavior details: Accepts either `ACPI_TYPE_INTEGER` or a buffer containing a little-endian `u32`, explicitly handling firmware that behaves like Windows’ buffer-normalizing WMI stack.
- Risks: Returns generic `-EIO` for ACPI method failure and `-ENXIO`/`-ENODATA` for malformed output; callers need to treat these as firmware contract failures, not just transient errors.
- Study notes: The buffer-to-`u32` fallback is the key compatibility detail here.
